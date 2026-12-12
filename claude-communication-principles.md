# 결정 요청과 문제 보고를 잘 전달하는 원리

이 문서는 `mattpocock/skills` 저장소의 skill들이 "사용자가 결정해야 하는 것"과 "문제가 발생한 것"을 어떻게 전달하라고 하는지 정리한 것입니다. 핵심 원리 10개를 먼저 적고, 원리마다 근거가 되는 skill 원문을 그대로 붙였습니다.

- 기준 시점: 2026-12-12, 커밋 `26fa27a`
- 읽은 범위: `skills/` 아래 문서 전체(78개)와 저장소 방침 문서(`GLOSSARY.md`, `SCOPE.md`, `CONTRIBUTING.md`, `.agents/`, `.out-of-scope/`)
- 읽지 않은 범위: `docs/` 아래의 사람용 소개 페이지, `README.md`, `CHANGELOG.md`, `.changeset/`, 스크립트와 템플릿 파일
- 주의: `in-progress/` 폴더의 skill은 베타라서 내용이 바뀔 수 있습니다. 아래에서 "(베타)"로 표시했습니다.

이 저장소에는 이 주제만 다루는 일반 규칙이 따로 없습니다. 아래 원리는 여러 skill에 흩어진 규칙을 묶어서 정리한 해석입니다. 원문 인용은 skill 파일의 문장 그대로입니다.

## 한눈에 보기

1. 사실은 에이전트가 찾고, 결정만 사용자에게 묻는다.
2. 추천안을 먼저 내고, 한마디로 답할 수 있게 묻는다.
3. 선택지마다 얻는 것과 잃는 것을 함께 보여 준다.
4. 문제는 조용히 넘기지 않고 드러낸다.
5. 막혔으면 멈추고, 시도한 것과 필요한 것을 구체적으로 말한다.
6. 문제가 아닌 것은 보고하지 않는다.
7. 결과는 증거와 함께, 구분해서 보고한다.
8. 밖으로 나가는 행동은 하기 전에 무엇을 할지 말한다.
9. 질문은 묶어서, 준비된 상태로 하고, 답을 기다리는 동안 멈추지 않는다.
10. 사용자가 읽는 글은 사용자의 말로 쓴다.

## 1. 사실은 에이전트가 찾고, 결정만 사용자에게 묻는다

파일이나 도구로 확인할 수 있는 것은 사용자에게 묻지 않습니다. 반대로 결정은 에이전트가 대신 내리지 않습니다. 사소한 일마다 허락을 구하는 것도 피합니다.

`skills/productivity/grilling/SKILL.md`

> Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. The _decisions_ are the user's: put each to them and wait.

> The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.

`skills/engineering/wayfinder/SKILL.md`

> A HITL ticket only resolves through that live exchange; the agent never stands in for the human's side of it (a grilling agent that answers its own questions has broken this).

`skills/in-progress/writing-fragments/SKILL.md` (베타)

> Append silently. Don't ask permission for each fragment. Mention what you added in passing ("adding that"), but don't interrupt the conversation with save dialogs.

## 2. 추천안을 먼저 내고, 한마디로 답할 수 있게 묻는다

질문만 던지지 않고 추천 답을 함께 냅니다. 사용자가 "yes" 한마디로 추천안을 받아들일 수 있게 문장을 씁니다. 설명은 선택이 실제로 갈릴 때만 붙입니다.

`skills/productivity/grilling/SKILL.md`

> Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

> Word each question so "yes" accepts your recommended answer.

`skills/engineering/setup-matt-pocock-skills/SKILL.md`

> Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches; skip the section entirely when exploration already settled it (Section B when `triage` isn't installed, Section C when there's only one bounded context).

`skills/engineering/codebase-design/DESIGN-IT-TWICE.md`

> After comparing, give your own recommendation: which design you think is strongest and why. If elements from different designs would combine well, propose a hybrid. Be opinionated: the user wants a strong read, not a menu.

`skills/engineering/triage/SKILL.md`

> **Recommend.** Tell the maintainer your category and state recommendation with reasoning, plus a brief codebase summary relevant to the request (including whether it's already implemented). Wait for direction.

## 3. 선택지마다 얻는 것과 잃는 것을 함께 보여 준다

사용자가 결정하려면 각 선택의 대가를 알아야 합니다. 선택지 옆에 무엇을 얻고 무엇을 놓치는지, 얼마나 확신하는지, 되돌릴 수 있는지를 적습니다.

`skills/engineering/tdd/SKILL.md`

> Ask: "What's the public interface, and which seams should we test?" Give each proposed seam a one-line note on what it catches and what it misses.

`skills/engineering/improve-codebase-architecture/SKILL.md`

> - **Recommendation strength**: one of `Strong`, `Worth exploring`, `Speculative`, rendered as a badge

> End the report with a **Top recommendation** section: which candidate you'd tackle first and why.

`skills/engineering/pr/SKILL.md`

> Describe whether it's a one-way or two-way door. You can walk back through two-way doors, but not one-way doors. A PR that is cheap to roll back is lower risk. Changes that involve destructive actions or hard-to-reverse decisions are one-way doors.

> The blast radius is the potential impact or scope of the changes introduced by this PR. Consider all possibilities.

`skills/in-progress/writing-shape/SKILL.md` (베타)

> When choosing how to render a block, weigh these tradeoffs out loud with the user, not silently:

## 4. 문제는 조용히 넘기지 않고 드러낸다

모순, 충돌, 빠진 자료를 발견하면 알아서 덮어쓰거나 넘어가지 않습니다. 무엇이 어긋나는지 구체적으로 말하고, 사용자가 고를 수 있는 길을 함께 제시합니다.

`skills/engineering/domain-modeling/SKILL.md`

> When the user states how something works, check whether the code agrees. If you find a contradiction, surface it: "Your code cancels entire Orders, but you just said partial cancellation is possible. Which is right?"

> When the user uses a term that conflicts with the existing language in `GLOSSARY.md`, call it out immediately. "Your glossary defines 'cancellation' as X, but you seem to mean Y. Which is it?"

`skills/engineering/setup-matt-pocock-skills/domain.md`

> If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

`skills/engineering/triage/SKILL.md`

> If state roles conflict, flag it and ask the maintainer before doing anything else.

> The maintainer can override at any time; flag transitions that look unusual and ask before proceeding.

`skills/engineering/triage/OUT-OF-SCOPE.md`

> If there's a match, surface it to the maintainer: "This is similar to `.out-of-scope/dark-mode.md`. We rejected this before because [reason]. Do you still feel the same way?"

`skills/engineering/diagnosing-bugs/SKILL.md`

> **If no correct seam exists, that itself is the finding.** Note it. The codebase architecture is preventing the bug from being locked down. Flag this for the next phase.

`skills/in-progress/writing-shape/SKILL.md` (베타)

> If the pile lacks something the article needs, name the gap explicitly: "We need an example here and the pile doesn't have one. Give me one now or we cut this section."

## 5. 막혔으면 멈추고, 시도한 것과 필요한 것을 구체적으로 말한다

진행할 수 없을 때는 추측으로 넘어가지 않습니다. 막혔다고 분명히 말하고, 무엇을 시도했는지 나열하고, 사용자에게 필요한 것을 구체적으로 요청합니다. 모르는 것은 지어내지 않습니다.

`skills/engineering/diagnosing-bugs/SKILL.md`

> Stop and say so explicitly. List what you tried. Ask the user for: (a) access to whatever environment reproduces it, (b) a redacted captured artifact (HAR file, log dump, core dump, screen recording with timestamps), or (c) permission to add temporary production instrumentation. Do **not** proceed to hypothesise without a loop.

> If the redacted output is not enough to diagnose the bug, say so and ask the user.

`skills/engineering/triage/SKILL.md`

> Capture everything resolved during grilling under "established so far" so the work isn't lost. Questions must be specific and actionable, not "please provide more info".

`skills/engineering/wizard/SKILL.md`

> Where you don't actually know the current UI or the exact command, say so and ask the user or check the docs: never invent steps that may not exist.

`skills/engineering/setup-matt-pocock-skills/SKILL.md`

> Done when `gh repo view` / `glab repo view` prints the project from inside this directory; if it can't, stop and tell the user what's missing.

`skills/engineering/wayfinder/SKILL.md`

> The agent drives it alone where it can (AFK); otherwise it hands the human a precise checklist (HITL).

## 6. 문제가 아닌 것은 보고하지 않는다

보고할 가치가 없는 것까지 올리면 진짜 문제가 묻힙니다. 없어도 되는 파일이 없다는 사실, 이론적으로만 가능한 충돌은 알리지 않습니다.

`skills/engineering/setup-matt-pocock-skills/domain.md`

> If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront.

`skills/engineering/improve-codebase-architecture/SKILL.md`

> **ADR conflicts**: if a candidate contradicts an existing ADR, only surface it when the friction is real enough to warrant revisiting the ADR. Mark it clearly in the card (e.g. a warning callout: _"contradicts ADR-0007, but worth reopening because…"_). Don't list every theoretical refactor an ADR forbids.

## 7. 결과는 증거와 함께, 구분해서 보고한다

"됐다"는 말만 하지 않고 실행한 명령과 출력을 보여 줍니다. 확인된 것, 실패한 것, 확인하지 못한 것을 섞지 않습니다. 검토하지 못한 부분과 어디를 찾아봤는지도 적습니다.

`skills/engineering/diagnosing-bugs/SKILL.md`

> Phase 1 is done when the loop is **tight** and **red-capable**: you can name **one command** (a script path, a test invocation, a curl) that you have **already run at least once** (show the invocation and its output, redacted), and that is:

`skills/engineering/triage/SKILL.md`

> Report what happened: confirmed (with code path), failed, or insufficient detail (a strong `needs-info` signal).

`skills/engineering/code-review/SKILL.md`

> Present the two reports under `## Standards` and `## Spec` headings, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the two axes are deliberately separate (see _Why two axes_).

> If the spec is missing, skip the Spec sub-agent and note this in the final report.

`skills/engineering/pr/SKILL.md`

> Concrete evidence that the change works. Show a before and after.

`skills/productivity/handoff/SKILL.md`

> Start the document with the date and time you wrote it, and tell the next agent that every claim was true then but may have moved on: check any state (branches, PRs, issues) before acting on it.

## 8. 밖으로 나가는 행동은 하기 전에 무엇을 할지 말한다

라벨 변경, 댓글, issue 생성, 파일 쓰기처럼 결과가 남는 행동은 실행 전에 무엇을 할지 보여 주고 확인을 받습니다. 기존 것을 덮어쓰지 않고, 무엇을 추가했는지 알립니다.

`skills/engineering/triage/SKILL.md`

> If the maintainer says "move #42 to ready-for-agent", trust them and apply the role directly. Confirm what you're about to do (role changes, comment, close), then act.

`skills/engineering/setup-matt-pocock-skills/issue-tracker-github.md`

> In a fork, `gh` can default to the upstream parent, so before the first `gh issue create` of a session, check the target with `gh repo view --json nameWithOwner` and confirm it with the user if it is not their repo.

`skills/engineering/setup-matt-pocock-skills/SKILL.md`

> Let them edit before writing.

`skills/engineering/to-tickets/SKILL.md`

> Iterate until the user approves the breakdown.

`skills/engineering/wizard/SKILL.md`

> Then show the user the ordered list of stages and the values each produces, and confirm: they may add, drop, or reorder.

`skills/productivity/teach/SKILL.md`

> Confirm with the user before changing the mission.

`skills/in-progress/setup-ts-deep-modules/SKILL.md` (베타)

> If one exists, do **not** overwrite it: merge the four rules and the options in, and tell the user what you added.

## 9. 질문은 묶어서, 준비된 상태로 하고, 답을 기다리는 동안 멈추지 않는다

지금 답할 수 있는 질문을 한 번에 묻고, 다른 답에 따라 달라지는 질문은 다음 차례로 미룹니다. 사람에게 묻기 전에 할 수 있는 일을 다 해 둡니다. 이미 답이 나온 질문은 다시 묻지 않습니다. 사용자가 자리에 없으면 기본값으로 진행하고 그 가정을 적어 둡니다.

`skills/productivity/grilling/SKILL.md`

> A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

`skills/in-progress/loop-me/SKILL.md` (베타)

> - **Push right**: defer the checkpoint as far as it will go. Do maximal work before involving the human, so they are asked once, late, with everything prepared.
> - **Brief**: what a checkpoint presents, a tight, decision-ready summary (what was produced, why, and a link down to the asset itself), never the raw output. The user reads a brief, not a draft. Speed of review is imperative.

`skills/engineering/diagnosing-bugs/SKILL.md`

> **Show the ranked list to the user before testing.** They often have domain knowledge that re-ranks instantly ("we just deployed a change to #3"), or know hypotheses they've already ruled out. Cheap checkpoint, big time saver. Don't block on it; proceed with your ranking if the user is AFK.

`skills/engineering/prototype/SKILL.md`

> If the question is genuinely ambiguous and the user isn't reachable, default to whichever branch better matches the surrounding code (a backend module → logic; a page or component → UI) and state the assumption at the top of the prototype.

`skills/engineering/codebase-design/DESIGN-IT-TWICE.md`

> Show this to the user, then immediately proceed to Step 2. The user reads and thinks while the sub-agents work in parallel.

`skills/engineering/triage/SKILL.md`

> Parse any prior triage notes so you don't re-ask resolved questions.

`skills/productivity/to-questionnaire/SKILL.md`

> Order questions most-important-first, since async means you may only get one pass, and group them under `##` headings by theme once there are more than a handful.

> Every question is one idea, never compound, with an answer stub directly beneath, and a one-line _why this matters_ only where the question could be misread or invite a throwaway answer.

## 10. 사용자가 읽는 글은 사용자의 말로 쓴다

결과와 사용자가 결정할 것을 먼저 말하고, 세부는 사용자의 행동을 바꿀 때만 덧붙입니다. 번호나 내부 이름 대신 사용자가 아는 이름과 프로젝트 용어를 씁니다. 머뭇거리는 말과 서두는 뺍니다.

`skills/in-progress/chief-of-staff/SKILL.md` (베타)

> When it reports back, relay the result to the user: lead with the outcome and anything they must decide, and add detail only when it changes what they would do.

`skills/engineering/wayfinder/SKILL.md`

> Every map and ticket is an issue, so it has a **name**: its title. In everything the human reads (narration, the map's Decisions-so-far), refer to it by that name, never by a bare id, number, or slug. A wall of `#42, #43, #44` is illegible; names read at a glance.

`skills/engineering/setup-matt-pocock-skills/domain.md`

> When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

`skills/engineering/pr/SKILL.md`

> Skip all preambles and keep prose brief. Use the user's domain language from `GLOSSARY.md`.

`skills/engineering/improve-codebase-architecture/HTML-REPORT.md`

> No hedging, no throat-clearing, no "it's worth noting that…".

`skills/productivity/wait-what/SKILL.md` (메시지가 전달되지 않았을 때 사용자가 호출하는 교정 장치)

> Wait, I don't understand where you've got to here. Re-pitch that: give me a little bit of context, talk in ASD-STE100 Simplified Technical English, and use the ubiquitous language from `GLOSSARY.md` (follow `GLOSSARY-MAP.md` to the right one if the repo has more than one).

## 참고: 저장소가 일부러 채택하지 않은 것

`.out-of-scope/` 폴더에는 저자가 거절한 제안과 그 이유가 기록되어 있습니다. 질문 방식과 관련된 것은 두 가지입니다.

`.out-of-scope/native-question-tool.md`: 질문은 선택형 UI가 아니라 일반 대화 글로 합니다.

> Structured pickers push the model towards multiple-choice questions with pre-baked answers, which is the opposite of what grilling is for: open questions you answer in your own words, one branch of the decision tree at a time.

`.out-of-scope/question-limits.md`: 질문 개수에 상한을 두지 않습니다. 질문이 너무 많은 문제는 개수가 아니라 질문의 질 문제로 봅니다.

> Adding a hard cap would also conflate two different failure modes: a model that asks too many questions because the plan is genuinely under-specified (working as intended) vs. a model that asks redundant or low-value questions (a prompt-quality issue, not a quantity issue).
