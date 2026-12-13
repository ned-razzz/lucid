<p align="center">
  <img src="assets/lucid-light.svg" width="96" height="96" alt="Lucid light logo" />
</p>

<h1 align="center">Lucid</h1>

<p align="center">Agent Skills · Explanations that build on what you know</p>

<p align="center">
  <a href="https://github.com/ned-razzz/Lucid/stargazers"><img src="https://img.shields.io/github/stars/ned-razzz/Lucid?style=flat&color=yellow" alt="GitHub stars" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ned-razzz/Lucid?style=flat" alt="MIT license" /></a>
</p>

---

Lucid is an Agent Skill that explains difficult tasks and unfamiliar concepts
using what you already know. If a Codex answer skips a step, send **`$lucid`**
to have it explained another way.

## Installation

```powershell
git clone https://github.com/ned-razzz/Lucid.git
cd Lucid
./scripts/install-lucid-skill.ps1
```

## Usage

Suppose [adding a second server](evals/questions/01-aws-login-session.md)
starts logging users out when they refresh the page. Here’s an excerpt
from the original benchmark answer.

> **Codex**
>
> **로그인 세션을 각 서버의 메모리 대신, 두 서버가 함께 쓰는 저장소에 보관하세요.** Redis나 기존 데이터베이스를 사용할 수 있습니다.

If the whole answer is hard to follow, send just the skill name.
You don’t need to pinpoint what confused you.

```text
$lucid
```

Lucid explains the whole answer again, starting from what you know.
If it needs help choosing where to start, it may ask a question first.

> **Lucid** — 로그인할 때 쿠키와 세션이 각각 어떤 역할을 하는지 알고 있나요?
>
> **You** — 둘 다 이름만 들어봤어.

Here’s how Lucid might explain the problem and the fix.

> **Lucid**
>
> 로그인할 때 서버 A는 ‘이 사용자가 로그인했다’는 기록을 자기 메모리에 남깁니다. 이 기록이 **세션**입니다. 브라우저는 그 기록을 찾는 번호를 **쿠키**에 담아 뒀다가 페이지를 열 때마다 서버에 보냅니다.
>
> 서버가 한 대일 때는 새로고침해도 항상 A가 그 번호로 기록을 찾았습니다. 서버를 두 대로 늘리면 다음 요청은 B가 받을 수도 있습니다. B는 번호를 받아도 자기 메모리에 해당 기록이 없어서 다시 로그인을 요구합니다.
>
> 그래서 **두 서버가 같은 곳에 로그인 기록을 저장하고 조회하도록** 바꾸면 됩니다. Redis나 기존 데이터베이스를 함께 쓰면 A에서 로그인한 뒤 B가 요청을 받아도 같은 기록을 찾을 수 있습니다.

To reuse your background across projects, opt in when Lucid first asks to save
[`~/.lucid/profile.md`](skills/lucid/references/interview.md). Lucid then updates
it automatically with only what you confirm. Saving is optional.

## Benchmark

| Condition | Answer excerpt (one run, `gpt-6.2-sol`, low reasoning effort) |
| --- | --- |
| Baseline | 발행자의 `BEST_EFFORT`는 구독자가 요구하는 `RELIABLE`을 충족하지 못합니다. ROS 2는 토픽 이름과 메시지 타입이 같아도 QoS가 호환되지 않으면 발행자와 구독자를 연결하지 않습니다. |
| Lucid | `RELIABLE` 구독자는 전송 중 메시지가 누락되면 발행자가 재전송할 수 있어야 한다고 요구합니다. `BEST_EFFORT` 발행자는 재전송을 보장하지 않으므로 이 요구를 충족하지 못합니다. 그래서 일부 영상만 누락되는 게 아니라, 발행자와 구독자가 아예 매칭되지 않습니다. |
| Short prompt for a junior developer | `BEST_EFFORT` 발행자는 메시지 전달을 보장하지 않으므로, 신뢰성 있는 전달을 요구하는 `RELIABLE` 구독자와 호환되지 않습니다. 그래서 영상이 가끔 누락되는 것이 아니라, 이 발행자로부터 아예 수신되지 않습니다. |

## Credits and license

Lucid is based on [scrooge-mode](https://github.com/Kir93/scrooge-mode).
Its Korean writing guidance draws on
[fluent-korean](https://github.com/snflkd/fluent-korean).

Released under the [MIT license](LICENSE).
