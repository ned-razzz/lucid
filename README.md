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

Copy the full [`skills/lucid`](skills/lucid) folder, including `agents/` and
`references/`, to one of these Codex locations.

| Scope | Destination |
| --- | --- |
| One project | `.agents/skills/lucid` under the project root |
| All your projects | `~/.agents/skills/lucid` in your home directory |

On Windows, install for all projects with PowerShell.

```powershell
git clone https://github.com/ned-razzz/Lucid.git
cd Lucid
./scripts/install-lucid-skill.ps1
```

Already cloned the repo? Run only the last command from its root.
The [installer](scripts/install-lucid-skill.ps1) overwrites matching files.

## Usage

Codex [only uses Lucid when you ask](skills/lucid/agents/openai.yaml).
To **revisit the last answer**, send the skill name alone.

```text
$lucid
```

For a **new question**, mention what you know so Lucid can skip the basics.

```text
$lucid I know how branches and commits work. Why does rebase change
a commit's ID if my edit stays the same?
```

A commit’s ID depends in part on its parent’s ID. When Git replays your
edit on a different parent, the new commit gets a different ID.

For a **multi-step task**, ask Lucid to trace the code in your project.

```text
$lucid Trace how this project turns two camera images into a robot position.
I'm unsure where to start.
```

Lucid fills small gaps as it goes. If it’s unclear where to start, Lucid asks
which steps you know in one message and waits for your reply.

You can say, “I understand camera callbacks. Start with how two images give us
depth.” You can also ask for a direct answer without questions.

### Optional reader profile

Lucid asks once for permission to save and update `~/.lucid/profile.md` across projects.
**You can decline or skip this question** and still get an explanation.

If you agree, Lucid automatically saves only confirmed skills, knowledge gaps,
and lasting preferences. It checks each new topic separately.
You can correct an entry or stop updates at any time.

```text
$lucid I can now resolve rebase conflicts. Update my Git background.
```

```text
$lucid Stop saving updates to my profile.
```

Stopping updates leaves existing notes in place. See the
[interview and profile guide](skills/lucid/references/interview.md) for details.

## Benchmark

Why does a [ROS 2 camera subscriber](evals/questions/02-ros2-qos.md) receive
**no frames at all**? The publisher uses `BEST_EFFORT`, but the subscriber
requires `RELIABLE`.

All three answers recommend switching the subscriber to `BEST_EFFORT`.
Here’s how each explains why.

| Condition | Answer excerpt (one run, `gpt-6.2-sol`, low reasoning effort) |
| --- | --- |
| Baseline | 발행자의 `BEST_EFFORT`는 구독자가 요구하는 `RELIABLE`을 충족하지 못합니다. ROS 2는 토픽 이름과 메시지 타입이 같아도 QoS가 호환되지 않으면 발행자와 구독자를 연결하지 않습니다. |
| Lucid | `RELIABLE` 구독자는 전송 중 메시지가 누락되면 발행자가 재전송할 수 있어야 한다고 요구합니다. `BEST_EFFORT` 발행자는 재전송을 보장하지 않으므로 이 요구를 충족하지 못합니다. 그래서 일부 영상만 누락되는 게 아니라, 발행자와 구독자가 아예 매칭되지 않습니다. |
| Short prompt for a junior developer | `BEST_EFFORT` 발행자는 메시지 전달을 보장하지 않으므로, 신뢰성 있는 전달을 요구하는 `RELIABLE` 구독자와 호환되지 않습니다. 그래서 영상이 가끔 누락되는 것이 아니라, 이 발행자로부터 아예 수신되지 않습니다. |

> The [benchmark](evals/benchmark.py) generates answers for manual review.
> It passes the [skill instructions](skills/lucid/SKILL.md) directly to the model
> with tools disabled, so it skips interviews and profile updates.

Run from the repository root with Python 3.11+ and a signed-in Codex CLI.

```powershell
python -X utf8 evals/benchmark.py
```

Compare the 18 answers in `evals/results/<timestamp>/<model>/`.
Each model (`gpt-6.2-sol` and `gpt-6.3-astra`) answers
[three questions](evals/questions/README.md) under all three conditions.

## Credits and license

Lucid is based on [scrooge-mode](https://github.com/Kir93/scrooge-mode).
Its Korean writing guidance draws on
[fluent-korean](https://github.com/snflkd/fluent-korean).

Released under the [MIT license](LICENSE).
