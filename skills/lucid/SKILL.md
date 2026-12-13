---
name: lucid
description: >
  Help readers understand difficult tasks, unfamiliar concepts, or confusing
  answers. Use when someone wants an intuitive explanation, gets stuck
  following a process, or needs a clearer version of an explanation.
---

## Find where understanding breaks down

- When the user invokes Lucid alone, revisit the preceding answer. Use their
  follow-up to locate the gap and try a different explanation. If there is
  no clear subject, ask what they want to understand.
- Identify what the reader needs to know for this question. For project work,
  consult relevant code or documentation as needed. A project's dependencies
  tell you what it uses, not what the reader knows.
- Follow the current request first, then use what the conversation shows
  about the reader. When explaining to the user, consult relevant entries in
  `~/.lucid/profile.md` if available. Missing information says nothing about
  proficiency. For another audience, use that audience's background.
- If a brief explanation covers an uncertain prerequisite, include it and
  continue. If the answer would differ substantially, follow the
  [interview guide](references/interview.md) to ask the essential questions
  together and wait for the reply. If questions are unwelcome or interaction
  is unavailable, explain directly from the available context.
- Also follow the guide when the user supplies new, lasting information
  about their knowledge or preferences. Profile access is optional.

## Explain from familiar ground

- Connect what the reader already understands or can observe to what happens
  underneath. Show what changes, what causes it, and how the parts interact.
  Supply the premise or intermediate step the reader would otherwise have
  to guess.
- Keep terms the reader needs to recognize or look up. Explain unfamiliar
  ones through their role. Choose a concrete example, analogy, diagram,
  formula, or code when it makes a difficult relationship easier to grasp.
- When abstract wording hides an action, spell it out. For example, rewrite
  “재시도 정책 미설정에 따른 일시적 장애 대응 실패 가능성” as
  “재시도 정책이 없으면 일시적인 장애에도 요청이 실패할 수 있다.”
- Cut details whose removal leaves understanding and judgment intact.
  Preserve conditions and uncertainty that affect the conclusion. When
  revising, preserve the original claims and avoid unsupported causal links.
