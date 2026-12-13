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

Lucid is an Agent Skill for making sense of difficult tasks, unfamiliar concepts,
and answers that skip a step. If an answer leaves you wondering *why*, send
`$lucid` on its own in Codex. Lucid revisits the previous answer and explains
it from a different angle.

## Installation

Copy the entire [`skills/lucid`](skills/lucid) folder, including `agents/` and
`references/`, to one of these locations for Codex.

| Scope | Destination |
| --- | --- |
| One project | `.agents/skills/lucid` under the project root |
| All your projects | `~/.agents/skills/lucid` in your home directory |

On Windows, you can install for all your projects from PowerShell.

```powershell
git clone https://github.com/ned-razzz/Lucid.git
cd Lucid
./scripts/install-lucid-skill.ps1
```

If you already have a checkout, run the last command from the repository root.
The [installer](scripts/install-lucid-skill.ps1) overwrites matching files in
your installed copy.

## Usage

Codex uses Lucid [only when you explicitly invoke it](skills/lucid/agents/openai.yaml).
To revisit the last answer, send just the skill name.

```text
$lucid
```

For a new question, tell Lucid where you got stuck. A single detail about what
you already understand can help it skip the basics.

```text
$lucid I know how branches and commits work. Why does rebasing change a
commit's ID if the change I made to the file is the same?
```

Lucid can start with the missing link here. A commit's ID depends in part on
its parent. Replaying the same change on a different parent creates a new
commit with a different ID.

For a longer task, you can ask Lucid to follow the code in your project.

```text
$lucid Trace how this project turns two camera images into a robot position.
I'm unsure where to start.
```

If the starting point matters, Lucid asks which stages you know in one message
and waits for your reply. You might answer, “I can follow the camera callbacks.
Start with how two images give us depth.” For a small gap, Lucid explains it
inline. You can also ask it to answer directly without questions.

### Optional reader profile

Lucid can remember what you know and how you prefer to learn across projects.
Before saving anything, it asks for permission to create `~/.lucid/profile.md`
and update it automatically. You can decline or skip the question and still
get the explanation.

Once you agree, Lucid updates the profile with knowledge you state or
demonstrate and preferences that apply beyond the current request. It checks
unfamiliar topics separately. You can correct an entry or withdraw consent
at any time.

```text
$lucid I can now resolve rebase conflicts. Update my Git background.
```

```text
$lucid Stop saving updates to my profile.
```

Stopping updates leaves existing notes in place. See the
[interview and profile guide](skills/lucid/references/interview.md) for details.

## Benchmark

The [ROS 2 question](evals/questions/02-ros2-qos.md) asks why a camera subscriber
receives **no frames at all** when the publisher uses `BEST_EFFORT` and the
subscriber requires `RELIABLE`. All three answers recommend changing the
subscriber to `BEST_EFFORT`. Compare how they explain the cause.

| Condition | Excerpt from one run of `gpt-6.2-sol` at low reasoning effort |
| --- | --- |
| Baseline | 발행자의 `BEST_EFFORT`는 구독자가 요구하는 `RELIABLE`을 충족하지 못합니다. ROS 2는 토픽 이름과 메시지 타입이 같아도 QoS가 호환되지 않으면 발행자와 구독자를 연결하지 않습니다. |
| Lucid | `RELIABLE` 구독자는 전송 중 메시지가 누락되면 발행자가 재전송할 수 있어야 한다고 요구합니다. `BEST_EFFORT` 발행자는 재전송을 보장하지 않으므로 이 요구를 충족하지 못합니다. 그래서 일부 영상만 누락되는 게 아니라, 발행자와 구독자가 아예 매칭되지 않습니다. |
| Short prompt for a junior developer | `BEST_EFFORT` 발행자는 메시지 전달을 보장하지 않으므로, 신뢰성 있는 전달을 요구하는 `RELIABLE` 구독자와 호환되지 않습니다. 그래서 영상이 가끔 누락되는 것이 아니라, 이 발행자로부터 아예 수신되지 않습니다. |

> The [benchmark](evals/benchmark.py) compares single answers for manual review.
> It supplies the body of [SKILL.md](skills/lucid/SKILL.md) directly and disables
> tools. It does not test interviews or profile updates.

With Python 3.11 or later and a signed-in Codex CLI, run the full comparison
from the repository root.

```powershell
python -X utf8 evals/benchmark.py
```

The runner generates 18 answers across [three questions](evals/questions/README.md),
three conditions, and two models (`gpt-6.2-sol` and `gpt-6.3-astra`). Open
`evals/results/<timestamp>/<model>/` to compare the answers for each question.

## Credits and license

Lucid is based on [scrooge-mode](https://github.com/Kir93/scrooge-mode).
Its Korean writing guidance draws on
[fluent-korean](https://github.com/snflkd/fluent-korean).

Released under the [MIT license](LICENSE).
