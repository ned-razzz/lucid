## 결론

Lucid는 지금 진행 중인 **지침을 간소화하고 설명의 본질에 집중하는 방향**을 유지하는 게 좋겠습니다.

2026년 12월 13일 기준으로 OpenAI의 최신 모델 가이드, Codex 스킬 작성 지침, Anthropic의 스킬 연구 자료, Agent Skills 공식 가이드를 조사했습니다. 특히 OpenAI가 9월에 공개한 [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)는 지금 Lucid가 고민하는 문제를 직접 다룹니다.

조사 결과를 바탕으로 세 가지를 권장합니다.

- **모델이 이미 잘하는 일에 대한 지침은 최소화한다.**
- **Lucid만의 설명 품질 판단 기준을 구체화한다.**
- **모델이 업데이트될 때마다 각 지침의 효과를 검증한다.**

현재 작업본인 [skills/lucid/SKILL.md](skills/lucid/SKILL.md)를 기준으로 분석했습니다. 설치된 스킬은 첫 번째 지침의 언어와 일부 형식이 달랐습니다.

---

## 1. 최신 스킬 작성 트렌드

### ① 모델의 기본 능력을 신뢰한다

OpenAI는 GPT-6 Astra부터 과거 모델에 효과적이었던 상세한 절차와 강한 제약이 오히려 결과를 악화시킬 수 있다고 설명합니다.

현재 GPT-6.3 공식 가이드에서는 기존 프롬프트에서 범용적인 지침을 하나씩 제거하고, 동일한 작업과 추론 설정에서 결과를 비교하도록 권장합니다.

- [OpenAI — Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)
- [OpenAI — GPT-6.3 Prompting best practices](https://developers.openai.com/api/docs/guides/latest-model)

현재 설치된 OpenAI의 `skill-creator` 역시 같은 방향입니다.

| 과거에 흔했던 방식 | 최근 권장 방식 |
|---|---|
| 작업 절차를 순서대로 지정 | 원하는 결과와 판단 기준을 명시 |
| 발생 가능한 예외를 모두 나열 | 실제로 문제가 발생한 예외를 중심으로 작성 |
| 일반적인 모범 사례를 상세히 설명 | 모델의 결정을 바꾸는 정보만 제공 |
| 모든 응답에 동일한 형식 적용 | 작업 특성에 따라 형식 선택 |
| 지침을 계속 추가하며 개선 | 기존 지침의 필요성도 재검토 |

Lucid처럼 정답의 표현 방식이 다양한 글쓰기 스킬은 모델에 상당한 재량을 주는 편이 적합합니다.

### ② 스킬 설명은 자동 호출의 정확도에 집중한다

Codex는 처음부터 모든 `SKILL.md` 본문을 읽지 않습니다. 이름과 설명을 바탕으로 스킬을 선택한 뒤 본문을 읽습니다.

설치된 스킬이 많으면 설명이 잘릴 수도 있습니다. 따라서 `description`에는 어떤 요청에서 이 스킬이 필요한지가 명확해야 합니다.

[OpenAI — Agent Skills](https://developers.openai.com/codex/skills/) · [Agent Skills — Optimizing skill descriptions](https://agentskills.io/skill-creation/optimizing-descriptions)

### ③ 실패 사례에서 지침을 도출한다

Agent Skills 공식 가이드는 실제 작업 중에 발생한 문제, 사용자의 교정, 반복되는 실수에서 스킬의 지침을 추출하도록 권장합니다.

특히 모델이 이미 아는 지식과 일반적인 조언은 생략하고, 모델이 놓치기 쉬운 판단이나 구체적인 사례에 집중합니다.

[Agent Skills — Best practices for skill creators](https://agentskills.io/skill-creation/best-practices)

### ④ 모델이 발전하면 스킬의 필요성도 다시 평가한다

Anthropic은 스킬을 크게 두 종류로 구분합니다.

| 유형 | 목적 | 모델 발전의 영향 |
|---|---|---|
| Capability uplift | 기본 모델이 잘하지 못하는 능력 보완 | 필요성이 감소할 수 있음 |
| Workflow | 조직이나 사용자의 고유한 작업 방식 제공 | 모델이 발전해도 가치가 유지될 수 있음 |

Lucid는 두 성격을 모두 가지고 있지만, 현재는 첫 번째 성격이 강합니다.

따라서 장기적으로는 **Lucid가 생각하는 좋은 설명이 무엇인지**에 집중하는 편이 좋습니다.

[Anthropic — Improving skill-creator: Test, measure, and refine Agent Skills](https://claude.com/resources/articles/improving-skill-creator-test-measure-and-refine-agent-skills)

---

## 2. 현재 Lucid 지침 평가

Git에 커밋된 55줄의 지침과 현재 작업 중인 14줄의 지침을 비교했습니다.

이미 최신 스킬 작성 방향을 상당 부분 반영했습니다.

| 변경 사항 | 평가 |
|---|---|
| `core`, `flow`, `steps` 제거 | 좋음. 설명 수준을 요청과 맥락에 맞게 조절할 수 있음 |
| 한국어·영어 문법 규칙 제거 | 좋음. 최신 모델이 기본적으로 수행할 수 있는 영역 |
| 문서 작성 가이드 분리 파일 제거 | 현재 범위에서는 적절함 |
| 불필요한 내용 제거 기준 구체화 | 매우 좋음 |
| 생략된 논리적 연결 설명 | Lucid의 핵심 가치 |
| 명사 나열을 풀어 쓰는 예시 | 유지 권장 |

다만 현재 다섯 가지 지침에도 개선할 부분이 있습니다.

### 지침 1. 독자가 경험하는 상황부터 설명

[SKILL.md:10](skills/lucid/SKILL.md#L10)

> When explaining how something works or why it happens, start with a situation the reader can observe or experience.

**의도는 좋지만 시작 방식을 고정하는 점이 아쉽습니다.**

사용자가 이미 상황을 충분히 설명했을 때 모델이 이를 반복할 수 있습니다. 수식이나 코드 자체를 이해하려는 질문에도 불필요한 도입부가 생길 수 있습니다.

예를 들어 다음 질문을 생각해 볼 수 있습니다.

> 서버를 두 대로 늘렸더니 가끔 로그인이 풀려. 왜 그래?

현재 지침이 유도할 수 있는 답변은 다음과 같습니다.

> 웹사이트에 로그인한 뒤 페이지를 새로 고쳤는데 갑자기 로그인이 풀리는 상황을 생각해 보자.

이 경우 독자는 이미 그 상황을 알고 있습니다. 다음 설명이 더 유용합니다.

> 서버 A에서 로그인한 뒤 다음 요청이 서버 B로 전달되면, 서버 B에는 로그인 정보가 없어 사용자를 알아보지 못한다.

독자가 경험하는 현상과 내부 동작을 연결한다는 목적을 남기는 게 좋겠습니다.

**제안**

> Connect what the reader observes to what happens underneath. Use a concrete situation when it makes the mechanism easier to follow.

### 지침 2. 불필요한 내용 제거

[SKILL.md:11](skills/lucid/SKILL.md#L11)

> Cut details whose removal leaves their understanding and judgment intact.

**현재 지침 중 가장 잘 작성된 문장이라고 생각합니다.**

일반적인 간결성 지침보다 무엇을 제거해도 되는지 판단하기 쉽습니다.

특히 `judgment`를 포함한 것이 좋습니다. 독자가 내용을 이해하더라도 올바른 결정을 내리기 위해 필요한 조건이 있을 수 있기 때문입니다.

이 지침은 거의 그대로 유지하는 것을 권장합니다.

### 지침 3. 생략된 논리적 연결 설명

[SKILL.md:12](skills/lucid/SKILL.md#L12)

> Supply the premise or intermediate step the reader needs to connect two ideas.

**Lucid가 가장 집중해야 할 영역입니다.**

저장소에 남아 있는 [기존 ROS 2 평가 결과](evals/results/20261102T144921736235Z/02-ros2-qos.md)를 보면 과거 Lucid가 다음과 같이 답했습니다.

> 구독자가 `RELIABLE`을 요구하지만 발행자는 `BEST_EFFORT`만 제공하므로 QoS가 호환되지 않는다. 따라서 구독자는 발행자의 메시지를 받지 못한다.

관련 지식이 부족한 독자에게는 여전히 의문이 남습니다.

- `RELIABLE`과 `BEST_EFFORT`는 무엇이 다른가?
- 설정이 다르면 왜 메시지를 아예 받지 못하는가?

다음처럼 설명하면 독자가 직접 추론해야 하는 부분이 줄어듭니다.

> `RELIABLE` 구독자는 메시지가 누락되면 다시 전달해 줄 수 있는 발행자를 요구한다. `BEST_EFFORT` 발행자는 이를 보장하지 않는다. ROS 2는 발행자가 구독자의 요구를 충족하지 못하면 둘을 연결하지 않으므로 영상이 전달되지 않는다.

이전 평가 결과에서 확인할 수 있는 좋은 개선 사례입니다. 현재 작업본의 성능을 측정한 결과는 아닙니다.

현재 지침에 독자의 사전 지식을 고려한다는 기준을 추가하면 더 좋아질 것 같습니다.

**제안**

> Identify what the reader would have to infer to follow the explanation. Supply missing premises, intermediate steps, or causal links they are unlikely to know.

다만 글을 교정하는 과정에서는 원문에 근거가 없는 인과관계를 만들어 내지 않도록 주의해야 합니다.

### 지침 4. 전문 용어 유지

[SKILL.md:13](skills/lucid/SKILL.md#L13)

**유지하는 편이 좋습니다.**

특히 기술 설명에서 유용합니다.

전문 용어를 무조건 쉬운 말로 바꾸면 독자가 실제 코드, 설정이나 공식 문서에서 해당 개념을 다시 찾기 어려워집니다.

현재 지침을 조금 더 간결하게 표현할 수 있습니다.

> Keep technical names the reader needs to recognize or look up. Explain unfamiliar terms through their role in the situation.

### 지침 5. 명사 나열 해소

[SKILL.md:14](skills/lucid/SKILL.md#L14)

**예시까지 유지하는 것을 권장합니다.**

> 재시도 정책 미설정에 따른 일시적 장애 대응 실패 가능성

↓

> 재시도 정책이 없으면 일시적인 장애에도 요청이 실패할 수 있다.

이 예시는 Lucid가 원하는 한국어 문장의 특성을 효과적으로 전달합니다.

다만 해당 지침의 적용 범위를 명사 나열에서 행위나 변화가 드러나지 않는 표현 전반으로 조금 넓힐 수 있습니다.

> When abstract wording hides who does what or what changes, make the action explicit.

---

## 3. 가장 중요한 개선점

현재 Lucid에는 두 가지 원칙을 보완할 가치가 있습니다.

### 독자가 이미 알고 있는 내용을 고려한다

독자의 이해를 돕는 스킬에서 중요한 판단은 어디까지 설명해야 하는가입니다.

같은 질문도 독자의 사전 지식에 따라 필요한 설명이 달라집니다.

| 독자 | 필요한 설명 |
|---|---|
| 비개발자 | 서버가 로그인한 사용자를 기억하는 방식 |
| 주니어 개발자 | 세션 ID와 서버의 세션 저장소 사이의 관계 |
| 백엔드 개발자 | 서버별 세션 저장으로 발생하는 문제와 해결 방법 |

과거의 `core`, `flow`, `steps`를 복원할 필요 없이 다음 지침으로 접근할 수 있습니다.

> Use the reader’s question and context to judge what they already understand and what still needs explaining.

### 원문을 교정할 때 의미를 보존한다

현재 Lucid는 설명 생성과 기존 글의 교정을 모두 지원하지만, 교정 작업에서 지켜야 할 의미 보존 기준이 충분히 명시되어 있지 않습니다.

예를 들어 다음 문장이 있습니다.

> 캐시 정책 변경 이후 응답 시간이 감소했다.

이를 자연스럽게 고치면서 다음처럼 바꿀 위험이 있습니다.

> 캐시 정책을 변경해서 응답 시간이 줄었다.

시간적 선후관계가 인과관계로 바뀌었습니다.

논리적 연결을 보완하라는 Lucid의 핵심 지침이 오히려 이런 문제를 유발할 수도 있습니다.

**제안**

> When revising, preserve the original claims, qualifications, and degree of certainty. Do not invent connections the source does not support.

이것은 추가할 가치가 높은 제약이라고 생각합니다.

---

## 4. 추천하는 SKILL.md 초안

현재의 간결한 구조를 유지하면서 위 내용을 반영하면 다음과 같습니다.

```markdown
---
name: lucid
description: >
  Explain concepts, mechanisms, and causes intuitively. Use when
  the user wants to understand how or why something works, or
  wants dense, rambling, or disconnected prose made clearer.
---

- Use the reader’s question and context to judge what they already
  understand and what still needs explaining.

- Connect what the reader observes to what happens underneath.
  Use a concrete situation when it makes the mechanism easier
  to follow.

- Supply missing premises or intermediate steps the reader would
  otherwise have to infer. A transition word cannot supply a
  missing step.

- Cut details whose removal leaves the reader’s understanding
  and judgment intact. Preserve conditions and uncertainty that
  affect the conclusion.

- Keep names the reader needs to recognize or look up. Explain
  unfamiliar terms through their role in the situation.

- When abstract wording hides what happens, make the action or
  change explicit. For example, rewrite “재시도 정책 미설정에 따른
  일시적 장애 대응 실패 가능성” as “재시도 정책이 없으면 일시적인
  장애에도 요청이 실패할 수 있다.”

- When revising, preserve the original meaning and degree of
  certainty. Do not invent connections the source does not support.
```

### 의도적으로 제외한 지침

- 항상 결론부터 설명하기
- 항상 구체적인 상황부터 설명하기
- 코드·수식·수치의 사용 시점 지정
- 답변 길이와 설명 단계 지정
- 한국어 문체 강제
- 답변 전후 자체 점검 절차
- 특정 Markdown 형식 강제

이러한 지침은 실제 평가에서 반복적인 문제가 확인되면 그때 추가하는 것을 권장합니다.

`references/`나 `scripts/`도 현재 Lucid에는 필요하지 않아 보입니다.

---

## 5. 모델 변화에 대응하는 평가 방식

개인적으로는 **SKILL.md를 수정하는 것보다 평가 체계를 개선하는 일이 장기적으로 더 중요하다**고 생각합니다.

OpenAI와 Anthropic 모두 스킬의 호출 여부와 실행 결과의 품질을 구분해서 평가하도록 권장합니다.

[OpenAI — Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills) · [Anthropic — Testing and iteration](https://claude.com/resources/guides/the-complete-guide-to-building-skills-for-claude/testing-and-iteration)

### 현재 평가 방식의 문제

[evals/benchmark.py](evals/benchmark.py)를 확인한 결과 다음 문제가 있습니다.

| 항목 | 현재 상태 |
|---|---|
| 모델 | `gpt-6-luna` 고정 |
| 추론 수준 | `medium` 고정 |
| 질문 | 한국어 기술 질문 3개 |
| 비교 대상 | 기본 응답, Lucid, 한 문장 프롬프트 |
| 스킬 적용 | 본문을 직접 프롬프트에 삽입 |
| 설명 수준 | 삭제된 `core`, `flow`, `steps`를 계속 삽입 |
| 교정 평가 | 없음 |
| 자동 호출 평가 | 없음 |

특히 현재 벤치마크는 존재하지 않는 설명 수준을 모델에 적용하도록 요청합니다. `--documentation` 옵션도 현재 작업본에서 삭제된 파일을 참조하고 있습니다.

[README.md](README.md#L49) 역시 이전 사용법을 안내하고 있어 함께 정리해야 합니다.

### 권장 평가 구성

기존 세 가지 비교 조건은 좋습니다. 여기에 개선안을 추가하는 방식으로 운영하면 됩니다.

| 조건 | 확인할 내용 |
|---|---|
| 기본 모델 | 스킬 없이 어디까지 잘하는가 |
| 한 문장 프롬프트 | 간단한 요청만으로 충분한가 |
| 현재 Lucid | 기존 지침이 제공하는 효과 |
| 개선된 Lucid | 변경으로 실제 품질이 향상되는가 |

모델과 추론 수준을 동일하게 유지한 상태에서 비교합니다.

평가 질문도 다음처럼 확장하는 것을 권장합니다.

| 평가 영역 | 예시 |
|---|---|
| 인과관계 | 서버를 두 대로 늘리면 왜 로그인이 풀리는가 |
| 직관적인 이해 | GPU 사용률이 낮은데 메모리는 왜 부족한가 |
| 논리적 연결 | 설명에서 생략된 중간 과정 보완 |
| 전문 용어 | 기술 용어를 유지하면서 초보자에게 설명 |
| 한국어 교정 | 과도한 명사화와 번역투 개선 |
| 의미 보존 | 상관관계를 인과관계로 바꾸지 않고 교정 |
| 간결성 | 이미 충분히 명확한 문장을 교정하도록 요청 |
| 전문가 대상 | 익숙한 배경지식의 불필요한 설명 여부 |
| 영어 | 영문 기술 설명과 문서 교정 |
| 형식 준수 | 한 문장, 표, 수식 등 사용자가 지정한 형식 |

답변의 길이는 보조 지표로만 사용하고, 다음 네 가지를 중심으로 평가하면 좋겠습니다.

1. 독자가 결론에 도달하기 위해 직접 추론해야 하는 부분이 남아 있는가?
2. 이해하거나 판단하는 데 불필요한 내용이 있는가?
3. 의미와 정확성, 조건과 불확실성이 보존되었는가?
4. 독자의 배경지식과 요청에 적합한가?

### 자동 호출도 별도로 평가

`description`을 변경할 때는 다음과 같은 사례를 사용하면 됩니다.

| 사용자 요청 | 기대 동작 |
|---|---|
| 이 오류가 왜 발생하는지 쉽게 설명해 줘 | 호출 |
| 이 설계 문서의 논리 흐름을 개선해 줘 | 호출 |
| 이 문장이 너무 딱딱한데 자연스럽게 풀어 줘 | 호출 |
| 이 오류를 수정해 줘 | 미호출 |
| 이 함수의 성능을 최적화해 줘 | 미호출 |
| 오타만 수정해 줘 | 미호출 |

자동 호출 범위는 실제 사용 경험에 따라 조정하면 됩니다.

---

## 6. 최종 권장 사항

| 우선순위 | 작업 |
|---|---|
| **P0** | 삭제된 설명 수준과 문서 가이드에 대한 README 및 평가 코드 정리 |
| **P1** | 상황부터 설명하도록 강제하는 지침 완화 |
| **P1** | 독자의 사전 지식 및 원문 의미 보존 기준 추가 |
| **P1** | 현재 지침과 개선안의 비교 평가 |
| **P2** | 자동 호출 평가와 한국어·영어 교정 평가 추가 |
| **P2** | 모델 업데이트마다 기존 지침의 필요성 재검토 |

Lucid의 설계 철학을 한 문장으로 정리한다면 다음을 추천합니다.

> **독자가 이해하고 판단하는 데 필요한 정보는 남기고, 그 정보를 이해하기 위해 독자가 직접 메워야 하는 간극을 줄인다.**

이 원칙은 모델이 발전해도 유효합니다. 앞으로 새로운 지침을 추가할 때도 이 목적에 실제로 기여하는지를 기준으로 판단하면 좋겠습니다.

이번에는 조사와 개선안 제안까지만 진행했습니다. 기존 파일은 수정하지 않았으며, 제안한 초안의 성능은 아직 모델 비교 평가로 검증하지 않았습니다.