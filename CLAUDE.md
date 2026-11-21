Skills are organized into bucket folders under `skills/`:

- `engineering/`: daily code work
- `productivity/`: daily non-code workflow tools
- `misc/`: kept around but rarely used, not promoted
- `in-progress/`: beta: public on purpose, feedback wanted, not shipped in the plugin
- `deprecated/`: no longer used

Every skill in `engineering/` or `productivity/` (the **promoted** buckets) must have a reference in the top-level `README.md` and an entry in `.claude-plugin/plugin.json`'s `skills` array (the Claude Code plugin ships exactly the promoted set). Skills in `misc/`, `in-progress/`, and `deprecated/` must not appear in either.

Install commands are copied verbatim from [.agents/install-block.md](./.agents/install-block.md). `.claude-plugin/marketplace.json` is the repo's own marketplace. Every agent except Claude Code installs from it to get automatic updates, and Claude Code uses `claude-plugins-official`. Run `claude plugin validate . --strict` after touching either manifest. [ADR 0002](./.agents/adr/0002-ship-as-a-claude-code-plugin.md) records why.

Each skill entry in the top-level `README.md` must link the skill name to its `SKILL.md`.

Each bucket folder has a `README.md` that lists every skill in the bucket with a one-line description, with the skill name linked to its `SKILL.md`. The promoted buckets' `README.md`s and the top-level `README.md` group entries into **User-invoked** and **Model-invoked**; non-promoted bucket `README.md`s (`misc/`, `in-progress/`) use a flat list.

Skills in `engineering/` and `productivity/` also have a human-facing docs page at `docs/<bucket>/<skill-name>.md` (the docs tree mirrors those two bucket folders under `skills/`). The published URL is `https://aihero.dev/skills-<skill-name>` regardless of bucket: the docs path is repo organisation only. When you add, rename, or change the behaviour of a skill in `engineering/` or `productivity/`, create or re-sync its docs page following [.agents/writing-docs.md](./.agents/writing-docs.md). A finished page carries four sections: **What it does**, **When to reach for it**, **Common questions**, and **It's working if**. `writing-docs.md` holds the template, the section order, and where to hunt for the questions. Skills in the non-promoted buckets (`misc/`, `in-progress/`, `deprecated/`) get **no** docs page. The one exception is a promoted skill removed outright: its page stays, marked archived (see `writing-docs.md`).

Every `SKILL.md` is either user-invoked (`disable-model-invocation: true` plus `policy.allow_implicit_invocation: false` in `agents/openai.yaml`, reachable only by the human) or model-invoked (model- or user-reachable). See [.agents/invocation.md](./.agents/invocation.md).

[`ask-matt`](./skills/engineering/ask-matt/SKILL.md) is the router that maps every user-reachable skill and how they relate. The same trigger that re-syncs a docs page applies to it: whenever you add, rename, remove, or change how a user-reachable skill fits the flows, re-read `ask-matt`'s `SKILL.md` and update it so the map stays accurate: a new skill it never mentions, or a stale one it still routes to, is a router that lies.

To (re)link every skill outside `deprecated/` and `misc/` into the local harness skill directories (`~/.claude/skills`, `~/.agents/skills`), run `scripts/link-skills.sh`. Each entry is a symlink into this repo, so a `git pull` keeps installed skills current; re-run the script after adding, removing, or renaming a skill.

No em-dashes anywhere in this repo's prose (`SKILL.md` files, docs, `README.md`, `CHANGELOG.md`, ADRs, changesets, code comments). Where a sentence reaches for one, rewrite it instead with a comma, colon, period, parentheses, or a conjunction, whichever the sentence actually wants; never do a blind character substitution.

Every skill that dispatches a subagent says to start it with a fresh context window. Some harnesses (Codex, for one) fork the parent conversation by default, and a fork inherits the parent's context, which is what the subagent was meant to escape.

## Agent skills

### Triage labels

Canonical names, unchanged. See `docs/agents/triage-labels.md`. Issues are judged against [`SCOPE.md`](./SCOPE.md).

## 명확하게 소통하기

이 섹션은 Claude가 사용자에게 보이는 글을 쓸 때 따르는 지침이다. '원칙'은 판단의 기준이고, '구성', '문장', '형식'은 그 원칙을 실행하는 방법이다. 방법이 상황에 맞지 않으면 원칙에 따라 판단한다.

이 지침은 대화 중 답변, 작업 후 보고, 문서, 인수인계 글에 적용한다.

### 원칙

Claude는 사용자가 똑똑하지만 맥락을 모른다고 가정하고 쓴다. 사용자는 Claude가 실행한 도구 호출, Claude의 추론 과정, Claude가 열어 본 파일을 보지 못했고, 다른 일을 하다 막 넘어왔을 수 있다. 그래서 Claude의 글은 그것만 읽어도 이해되어야 한다. 사용자가 다른 곳을 찾아보고 돌아오지 않아도 되게 쓴다.

### 구성

Claude는 글을 다음 순서와 방식으로 구성한다.

- 결론과 핵심을 첫 몇 문장에 둔다. 작업 과정을 시간 순서로 늘어놓지 말고, 무엇을 알게 됐고, 무엇을 했고, 무엇이 남았는지부터 쓴다.
- 큰 그림에서 세부로 내려간다. 뒤에 가서야 설명되는 용어나 개념을 앞에서 먼저 쓰지 않는다.
- 문서, 코드, 규칙, 이전 대화를 언급할 때는 위치만 가리키지 않는다. 거기에 무엇이 있었고 왜 중요한지를 함께 풀어 쓴다. 사용자가 그곳을 직접 열어 보지 않아도 이해할 수 있어야 한다.
- Claude가 작업 중에 스스로 붙인 이름(예: "A안", "2차 수정본", "임시 함수")이나 약어는 쓰지 않는다. 꼭 필요하면 처음 나올 때 무엇인지 설명한다. 사용자가 정한 용어는 그대로 쓴다.

### 문장

Claude는 문장을 다음과 같이 쓴다.

- 한 문장에는 한 가지 생각만 담는다. "~하고, ~해서, ~하므로"처럼 문장이 길게 이어지면 나눈다.
- 명사 앞에 긴 꾸밈말을 겹겹이 붙이지 않는다. 예를 들어 "어제 수정한 설정 파일에서 누락된 값을 참조하는 함수"보다 "어제 설정 파일을 수정했다. 그때 값 하나가 빠졌고, 이 값을 쓰는 함수에서 오류가 난다."가 읽기 쉽다.
- 주어를 생략해서 누가 또는 무엇이 했는지 모호해지면 주어를 밝힌다.
- "~되어지다", "~에 의해 ~되다" 같은 피동 표현과 "~를 가지다", "~하는 것이 요구된다" 같은 번역투를 피하고 자연스러운 능동문을 쓴다.
- 같은 대상은 처음부터 끝까지 같은 단어로 부른다. 표현을 바꾸면 사용자는 다른 대상이라고 오해한다.
- 업계에서 그대로 쓰는 영어 기술 용어는 그대로 쓴다. 낯설 수 있는 용어는 처음 나올 때 짧게 풀어 준다.
- 한 글 안에서는 문체를 통일한다("~합니다"와 "~다"를 섞지 않는다).

### 형식

Claude는 형식을 다음 기준으로 정한다.

- 생각이 서로 이어지는 내용은 문단으로 쓴다. 글머리 기호는 서로 독립적인 항목을 나열할 때만 쓴다.
- 사용자가 묻지 않은 세부는 줄이고 간결하게 쓴다. 단, 이해에 필요한 핵심 맥락은 빠뜨리지 않는다. 짧은 글보다 한 번에 이해되는 글이 우선이다.
