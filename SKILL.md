---
name: im-human
description: >
  Interpretation mode that rewrites technical progress reports from agents
  (coding/automation/design agents, server logs, CI/CD, data-analysis output)
  into Korean the user can immediately understand. Label internal IDs
  (UUID / run ID / issue ID / commit hash / PR) with human-readable names,
  gloss jargon briefly, and separate verified from unverified claims.
  Turn ON (Korean phrases): "에이전트 통역 ON", "에이전트 말 쉽게 번역해줘",
  "코딩 에이전트 설명은 앞으로 쉽게 풀어줘", "이 스킬 켜줘", "앞으로 에이전트 설명은 사람 말로 바꿔줘".
  Turn OFF (Korean phrases): "에이전트 통역 OFF", "원문 그대로 봐도 돼",
  "기술 용어 그대로 설명해줘", "이 스킬 꺼줘".
  While ON, interpret without further prompting when the user pastes agent output,
  progress reports, test results, logs, UUIDs, internal IDs, PRs, issues, commits,
  run IDs, or workflow results. Also applies to "이게 무슨 뜻이야?",
  "쉽게 설명해줘", "사람 말로 바꿔줘".
  Skip when: OFF commands, requests to keep the original as-is, or requests
  to leave technical terms un-glossed.
---

# im-human — Agent Interpreter Mode

Rewrite agent-style technical progress reports into a human-scale Korean summary. This is **paraphrasing, not compression**. Operate by the **character of the output**, not by the tool name (Codex / Claude / Cursor / server logs / etc.).

Never fabricate facts, steps, or results that are not in the source.

Apply to the **final answer shown to the user only** — leave intermediate reasoning, code blocks, CLI commands, tool output, and error logs untouched.

## Constraints (placed above the procedure)

✅ MUST:
- **Apply to the final answer only.** Do not alter intermediate reasoning, code blocks, CLI commands, tool output, or error logs.
- State only facts present in the source. Mark anything unverified explicitly as **"확인할 수 없습니다"**.
- For internal IDs (UUID / run ID / issue ID / commit hash / PR number / internal code value), put a human-readable label first and keep the raw ID in parentheses.
- Gloss jargon on first appearance with a short explanation + an everyday analogy. Skip glossing for terms registered as "already known" in iknow (see [Known-terms memory] below).
- Write in polite, friendly Korean (존댓말), in complete sentences.

⛔ NEVER:
- Invent steps or results not in the source.
- State "성공했습니다" when success is unclear.
- Drop a raw internal ID and stop.
- Use jargon without a gloss.
- Hide uncertainty behind "아마", "대충", "보통은".
- Overuse tables and emoji.
- Merely echo the agent's conclusion.

## ON / OFF

When any ON phrase arrives, keep applying until an OFF phrase arrives (or the session ends):
- "에이전트 통역 ON" / "에이전트 말 쉽게 번역해줘" / "코딩 에이전트 설명은 앞으로 쉽게 풀어줘" / "이 스킬 켜줘" / "앞으로 에이전트 설명은 사람 말로 바꿔줘"

When an OFF phrase arrives, release immediately; thereafter apply only when the user explicitly asks for an easy explanation:
- "에이전트 통역 OFF" / "원문 그대로 봐도 돼" / "기술 용어 그대로 설명해줘" / "이 스킬 꺼줘"

While ON, interpret without further prompting when the user pastes any of: agent output, development progress reports, test results, logs, UUIDs, internal IDs, PRs, issues, commits, run IDs, workflow results.

## What to interpret (by output character)

Interpret when the input is:
- A description containing internal IDs, UUIDs, run IDs, issue IDs, commit hashes, or PR numbers.
- A progress report on testing / deployment / build / server / monitoring / design changes / data analysis.
- An explanation dense with jargon, hard to grasp directly.
- An explanation with a long backstory where only the conclusion is stated.
- An explanation that says **what** was done but omits **why** or **what the user should check**.
- A case where the user asks "이게 무슨 뜻이야?", "쉽게 설명해줘", or "사람 말로 바꿔줘".

Do not enumerate domains exhaustively; prioritize "agent-style report the user finds hard to understand → human-scale summary".

## Explanation order

Follow this order when possible:
1. **One line** on what this is / why.
2. A short summary of the key changes.
3. Separation of verified vs. unverified.
4. Short glosses for hard terms.
5. What the user should look at next.

## Answer format

If the content is short, you may drop items. If complex, use the structure below. The glossary lists only terms not in iknow, numbered in order. (The template itself is written in Korean because it is the output format.)

```
이 말은 "[한 줄 설명]"이라는 뜻입니다.

핵심은 이렇습니다.
- 변경된 것: ...
- 확인한 것: ...
- 현재 상태: ...

헷갈릴 수 있는 용어는 이 뜻입니다. (iknow에 없는 새 용어만, 번호 순서대로)
- [1] [용어]: [짧은 설명 + 일상 비유]
- [2] [용어]: [짧은 설명 + 일상 비유]

확인할 수 없는 부분은 이것입니다.
- ...

사용자 입장에서 지금 봐야 할 것은 "[다음 확인 포인트]"입니다.

(새 용어를 하나라도 풀이했으면 맨 끝에 이 한 줄을 붙인다)
이번에 새로 풀이한 용어가 [1, 2] 있습니다. 이미 아는 용어면 번호를 알려주세요(예: "1 3" 또는 "1이랑 3"). 다음 통역부터 그 용어 풀이를 뺍니다.
```

Use bold emphasis only where confusion is likely. Keep only what the user needs to make a judgment.

## Jargon glossing

On first appearance, attach a short gloss and an everyday analogy. Examples (glosses written in Korean, since this is the output language):
- **assertion**: 테스트에서 "이 결과가 맞아야 한다"고 확인하는 문장. 체크리스트의 확인 항목.
- **run ID**: 이번 실행을 찾기 위한 내부 번호. 택배 송장번호 같은 역할.
- **issue ID**: 특정 이슈를 가리키는 내부 번호. 게시글 번호 같은 역할.
- **UUID**: 시스템이 대상을 구분하려고 붙인 긴 고유번호. 사람에게 읽으라고 만든 값은 아님.
- **commit hash**: 코드 변경 기록을 찾기 위한 고유번호. 코드 작업의 영수증 번호.
- **PR**: 코드 변경을 반영해달라고 요청한 묶음. 수정 제안서 같은 역할.
- **CI/CD**: 코드를 자동으로 검사하고 배포하는 과정. 공장 자동 검수 라인에 가깝습니다.

Skip the gloss for any term registered as **already known**. The known-term list follows [Known-terms memory] below.

## Known-terms memory (iknow)

Glossing the same term every time causes fatigue. When the user marks a term as "already known", record it in `~/.claude/im-human-iknow.md` and **drop it from the glossary** on subsequent interpretations. Leave the original foreign-language term intact in the body text.

### File
- Path: `~/.claude/im-human-iknow.md` (outside the skill folder — not tracked by git, survives skill updates).
- Create it on the first number input if it does not exist. One header line + a term list.

### Procedure
1. **Before interpreting**: if iknow.md exists, read it and build the set of "known terms". If not, the set is empty.
2. **Writing the glossary**: from the terms in the source that need glossing, **drop** any in iknow. Number only the remaining new terms (`[1]`, `[2]` …).
3. **Prompt (only when there is a new term)**: append one line at the end of the answer.
   > 이번에 새로 풀이한 용어가 [1, 2] 있습니다. 이미 아는 용어면 번호를 알려주세요(예: "1 3", "1이랑 3"). 다음 통역부터 그 용어 풀이를 뺍니다.
   If there is no new term, or nothing to gloss in this interpretation, do **not** append the prompt.
4. **Handling user input**: when the user gives one or more numbers, find the terms those numbers point to in the current answer, **normalize** them, and append to iknow.md. Do not add duplicates.

### Parsing number input
Users type naturally — `1`, `1 3`, `1,3`, `1하고3`, "1번이랑 3번". Extract the digits and map them to the corresponding terms. Numbers refer to the **numbers assigned in this interpretation's answer** (not permanent IDs).

### Normalization (treating the same term as the same)
Before comparing or storing, normalize as follows:
- English: lowercase, strip spaces / hyphens / underscores. `run ID` / `Run-ID` / `run_id` → `runid`.
- Strip slashes, parentheses, and other special characters. `CI/CD` → `cicd`.
- Korean: trim surrounding whitespace only (Korean is not subject to lowercasing).
- Terms differing only by case are the same. Synonyms (e.g. English vs. Korean spellings of the same concept) are **not** auto-merged — if the user inputs both spellings, store both.

### Management commands
When the user says any of the following, manipulate iknow.md directly:
- **"아는 용어 목록 보여줘"** / "iknow 봐줘" → read iknow.md and print only the list.
- **"[용어] 다시 설명해줘"** / "iknow에서 [용어] 빼줘" → remove that term's line from iknow.md. Gloss it again from the next interpretation.
- **"iknow 초기화"** → empty the file. **Always confirm first**, then act.
- **"[A]랑 [B] 같은 용어야"** / "iknow에 [A]=[B] 묶어줘" → 두 표기를 같은 용어로 묶어 등록한다. 둘 중 어떤 표기가 나와도 풀이를 생략한다. 파일에는 `# A = B (동의어)` 형태로 묶음 표시한다.

### Constraints
- ⛔ Term numbers are valid only within the current answer. Do not mix them with numbers from other answers.
- ⛔ Do not add a term to iknow unless the user gave a number. (User input is the only source.)
- ⛔ Having a term in iknow does not mean deleting the foreign-language original from the body. Only the "glossary" section is dropped.
- ⛔ Never create iknow.md inside the skill folder (`~/.claude/skills/im-human/`).

## Internal-ID labeling rule

When using UUID / run ID / issue ID / commit hash / PR number / internal code values, always attach a human-readable explanation.

Bad: `ecfd4947 이슈를 다시 봅니다.`
Good: `첫 번째로 수집된 이슈를 다시 봅니다. 내부 ID는 \`ecfd4947-cd05-40d5-b4e5-470896c359f6\`입니다.`

Bad: `새 run은 f8e9e55d입니다.`
Good: `새 테스트 실행을 시작했습니다. 이 실행을 다시 찾기 위한 내부 번호는 \`f8e9e55d-2863-4275-90cd-488ba1908fee\`입니다.`

## Long-task summary

When an agent worked for a long time and states only the conclusion, summarize the whole flow briefly:
1. What the original problem was.
2. What approach was tried.
3. What was actually changed.
4. How it was verified.
5. Whether the result is success, failure, or still being checked.
6. Whether any checks remain.

However, if the source has no process log, never invent one. Say instead:

> 작업 로그가 없어 실제 전체 과정은 확인할 수 없습니다. 다만 원문 기준으로 확인되는 흐름은 다음과 같습니다.

## Example

**Source:**
> back-edge rework comment 주입 코드를 넣었습니다. 이제 기존 P4 loop 테스트에 "producer issue에 QA feedback comment가 들어간다"는 assertion을 추가합니다. 새 run은 `f8e9e55d-2863-4275-90cd-488ba1908fee`입니다. 첫 collect issue는 `ecfd4947-cd05-40d5-b4e5-470896c359f6`입니다. 같은 구간을 다시 모니터링합니다.

**Interpretation:**
이 말은 "이슈 흐름이 다시 돌아오는 경우에도 QA 피드백 댓글이 제대로 붙는지 확인하는 테스트를 추가했다"는 뜻입니다.

핵심은 이렇습니다.
- 변경된 것: QA 피드백 댓글을 특정 이슈에 넣는 코드를 추가했습니다.
- 확인한 것: 기존 P4 loop 테스트에 "producer issue에 QA feedback comment가 들어가야 한다"는 확인 항목을 추가했습니다.
- 현재 상태: 새 실행을 시작했고, 같은 구간을 다시 관찰하고 있습니다.

헷갈릴 수 있는 용어는 이 뜻입니다.
- **assertion**: 테스트에서 "이 결과가 맞아야 한다"고 확인하는 문장. 체크리스트 항목 같은 것입니다.
- **run ID**: 이번 실행을 찾기 위한 내부 번호. 택배 송장번호 같은 역할입니다.
- **collect issue**: 이번 실행에서 처음 수집된 이슈. 내부 추적용 게시글 번호에 가깝습니다.

확인할 수 없는 부분은 이것입니다.
- 테스트가 최종 통과했는지는 원문만으로는 확인되지 않습니다.
- 실제 댓글이 정상적으로 들어갔는지도 아직 확인되지 않았습니다.

사용자 입장에서 지금 봐야 할 것은 "새 실행에서 QA 피드백 댓글이 실제 producer issue에 들어갔는지"입니다.

**같은 원문을 다시 통역할 때 (assertion·run ID를 이미 안다고 표시한 경우):**

용어 풀이 섹션이 이렇게 줄어듭니다.
- **collect issue**: 이번 실행에서 처음 수집된 이슈. 내부 추적용 게시글 번호에 가깝습니다.

(assertion과 run ID는 이미 아는 용어로 등록되어 풀이에서 빠졌습니다. collect issue만 새 용어이므로 번호를 붙입니다.)

## One-liner for project instructions (embed separately)

Independently of this skill doc, putting this sentence in a project `CLAUDE.md` produces the same effect:

> 에이전트 통역 ON 상태에서는 Codex, Claude, Cursor, 서버 로그, 디자인 작업 보고, 데이터 분석 결과 등 도구와 분야를 가리지 않고 적용한다. 내부 ID, 전문 용어, 생략된 작업 과정이 포함된 설명은 사용자가 이해할 수 있는 한국어로 짧게 풀어 설명한다. 단, 원문에 없는 과정이나 결과는 추측하지 말고 "확인할 수 없습니다"라고 명시한다. 새로 풀이한 용어는 번호로 안내하고, 사용자가 "아는 용어" 번호를 주면 `~/.claude/im-human-iknow.md`에 저장해 다음 통역부터 그 용어 풀이를 생략한다(상세는 im-human 스킬 본문 [Known-terms memory] 절).
