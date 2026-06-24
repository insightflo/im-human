# im-human — 에이전트 통역 스킬

에이전트(코딩/자동화/디자인 에이전트, 서버 로그, CI/CD, 데이터 분석 결과)의 기술적 진행 보고를 **사용자가 바로 이해하는 한국어**로 바꿔주는 통역 모드 스킬. 압축이 아니라 풀어쓰기.

## 핵심 규칙

- **최종 답변에만 적용** — 중간 추론·코드 블록·CLI 명령·도구 출력·에러 로그는 그대로 둔다.
- 내부 ID(UUID·run ID·issue ID·commit hash·PR 번호)에는 사람이 이해하는 라벨을 먼저 붙이고, 원문 ID를 괄호로 함께 쓴다.
- 전문 용어는 첫 등장 시 짧은 풀이 + 일상 비유.
- 확인된 것과 확인되지 않은 것을 구분. 원문에 없는 과정·결과는 추측하지 않고 "확인할 수 없습니다"로 명시.
- 친근한 존댓말, 완전한 문장.

## 켜기 / 끄기

ON(세션 유지): "에이전트 통역 ON", "에이전트 말 쉽게 번역해줘", "이 스킬 켜줘", "앞으로 에이전트 설명은 사람 말로 바꿔줘"
OFF: "에이전트 통역 OFF", "원문 그대로 봐도 돼", "이 스킬 꺼줘"

## 설치

### Claude Code

```bash
# 1) 소스 클론
git clone https://github.com/insightflo/im-human.git ~/Projects/skills/im-human
# 2) 글로벌 심링크
ln -s ~/Projects/skills/im-human ~/.claude/skills/im-human
```

또는 직접 복사:
```bash
mkdir -p ~/.claude/skills/im-human
cp SKILL.md ~/.claude/skills/im-human/SKILL.md
```

### Codex / Gemini / Cursor / Windsurf 등

각 에이전트 전역 지시 파일에 한 줄 추가:
```
@/절대경로/im-human/SKILL.md
```
- Codex: `~/.codex/AGENTS.md`
- Gemini: 전역 `GEMINI.md`
- @import 미지원 시 `SKILL.md` 본문을 통째로 주입(단일 파일).

## 사용

ON 상태에서 에이전트 출력·진행 보고·테스트 결과·로그·UUID·내부 ID·PR·issue·commit·run ID·workflow 결과를 붙여넣으면, 최종 답변을 사람 기준 한국어로 통역한다.

## 아는 용어 학습 (iknow)

이미 아는 용어도 매번 풀이하면 피로하므로, "이미 안다"고 표시한 용어는 기록해두고 다음 통역부터 **용어 풀이에서 뺀다**.

- 최초 통역 후 번호를 입력하면 `~/.claude/im-human-iknow.md`가 **자동 생성**된다 (스킬 폴더 밖이라 설치·업데이트 시 덮어쓰이지 않는다).
- 흐름: 새 용어만 번호로 나열 → "아는 번호 알려주면 다음부터 뺌" → 입력한 용어를 iknow에 저장.
- 관리: "아는 용어 목록 보여줘" / "[용어] 다시 설명해줘" / "iknow 초기화".

## 주의

[caveman](https://github.com/insightflo/caveman)(압축형)과 톤이 정반대(존댓말·완전 문장 ↔ 파편·단정)라 **동시 ON 금지**. 둘 중 하나만. 두 모드를 나눠 쓰려면: caveman은 과정용, im-human은 최종 답변용으로 운용.

## 라이선스

MIT
