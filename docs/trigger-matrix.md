# 트리거 × 스킬 매트릭스 (1.0.0 description, 2026-12-02)

각 `skills/<name>/SKILL.md`의 frontmatter `description`이 무엇으로 시작되는지와, 그 경계의 측정 상태. 0.17.0까지의 표(스킬마다 여러 트리거 문구, 충돌 쌍 일곱 개)는 커밋 `1d81981`의 이 문서에 있다.

## 1.0.0 — 단어는 `unknowns` 하나만 시작한다

- 단어 "unknowns"는 `unknowns` 스킬만 시작한다. 요청에 단어와 함수가 하는 일이 함께 있으면(`unknowns로 퀴즈 내줘`) `unknowns`가 로드되고, 그것이 함수를 실행한다.
- 함수 열 개의 description은 게이트 문장으로 끝난다. 이름표가 없는 다섯은 `Use only when the unknowns skill runs it.`, 이름표가 있는 다섯은 `Use only on "<label>" or when the unknowns skill runs it.`
- 슬래시 명령(`/unknowns:<skill>`)은 호스트가 description을 읽지 않고 로드한다.
- 일상 문구("make a plan", "teach me", "quiz me")는 트리거가 아니다. 함수를 말로만 지명하는 것("use the interview skill")도 시작하지 않는다.
- 게이트 문장은 `tests/test_portability.py`가 글자 그대로 고정한다(`.claude/rules/skill-writing.md` 18번).

이 문장이 된 경위: 1.0.0의 첫 description은 `Use only when invoked by name or when the unknowns skill runs it.`(이름표가 있는 다섯은 `Use only when invoked by name, on "<label>", or when …`)으로 끝났고, 그 상태로 잰 첫 측정에서 함수 이름이 든 일상 문구("Interview me before you plan anything", "Quiz me", "브레인스토밍 해줘")가 그 함수를 로드했다. "invoked by name"을 지운 뒤 그 케이스들은 아무것도 로드하지 않았다(아래 '측정').

## 한국어 문구

`description`은 0.5.1부터 영어 전용이다. 한국어는 `evals/trigger-ko-*` 케이스가 실제로 발화하는지로 보증하고, `tests/test_trigger_containment.py`가 "README.ko.md가 트리거로 광고하는 한국어 문구는 그 스킬의 `trigger-ko-*` 케이스 프롬프트에 있어야 한다"를 강제한다. 1.0.0의 README.ko.md가 트리거로 광고하는 한국어 문구는 `unknowns`의 "unknowns로 같이 진행해줘" 하나다. 함수 절의 한국어 예문(`unknowns로 인터뷰해줘` 등)은 `unknowns`를 거치는 호출의 예이지 그 함수의 트리거가 아니다.

## 갱신 방법

저장소 루트에서 아래를 돌리고, 출력 그대로 표를 고친다(스킬 이름 알파벳순). 괄호 안 숫자는 접힌 `description`의 글자 수이며 스킬당 200자 이하다(18번, 테스트가 강제).

```bash
python3 - <<'EOF'
import os, re
for name in sorted(os.listdir("skills")):
    path = os.path.join("skills", name, "SKILL.md")
    if not os.path.exists(path):
        continue
    fm = re.match(r"^---\n(.*?)\n---\n", open(path, encoding="utf-8").read(), re.DOTALL).group(1)
    keep, on = [], False
    for line in fm.split("\n"):
        if line.startswith("description:"):
            on = True
            continue
        if on:
            if line[:1].strip():          # 다음 최상위 키를 만나면 끝
                break
            keep.append(line.strip())
    desc = " ".join(keep)
    print("%-11s (%3d자) %s" % (name, len(desc), " | ".join(re.findall(r'"([^"]+)"', desc))))
EOF
```

`tests/test_trigger_containment.py`는 **README가 트리거로 광고하는 문구가 description에 실제로 있는지**를 CI에서 강제한다. 반대 방향(description에만 있고 README에 없는 문구)은 검사하지 않으므로, 이 표가 그 방향의 기록이다.

## 스킬별 시작 조건

| 스킬 | 따옴표 문구 (description 내) | 그 밖에 시작되는 길 | 길이 |
|------|------|--------|------|
| blindspot | blind spot pass | `unknowns`가 실행, 슬래시 | 177자 |
| brainstorm | — | `unknowns`가 실행, 슬래시 | 172자 |
| buy-in | buy-in doc | `unknowns`가 실행, 슬래시 | 163자 |
| deviation-log | deviation log | `unknowns`가 실행, 슬래시 | 164자 |
| interview | — | `unknowns`가 실행, 슬래시 | 133자 |
| prototypes | divergent prototypes | `unknowns`가 실행, 슬래시 | 166자 |
| quiz | — | `unknowns`가 실행, 슬래시 | 168자 |
| reference | — | `unknowns`가 실행, 슬래시 | 158자 |
| teach-me | — | `unknowns`가 실행, 슬래시 | 174자 |
| tweakable-plan | tweakable plan | `unknowns`가 실행, 슬래시 | 176자 |
| unknowns | unknowns | 슬래시 | 193자 |

`unknowns`의 description은 `Use only when the user calls it by the word "unknowns"; the word used in passing is not a call.`로 끝난다. 뒤 절이 역트리거다: 지나가는 말로 쓴 단어("too many unknowns in this estimate")는 호출이 아니다.

**따옴표 밖 문구 주의**: description 첫머리의 이름("Teach me my unknowns —", "Blind-spot pass —")은 따옴표 트리거가 아니다. blindspot은 첫머리가 "Blind-spot pass"이고 게이트의 이름표가 "blind spot pass"로, 둘은 다른 것이다.

## 측정 (claude-fable-5-2, high effort, Claude Code, 케이스당 1회)

로드된 것만 읽었다(Skill 호출과 세션 기록). 수치와 한계는 `CHANGELOG.md` 1.0.0.

- **"invoked by name" 게이트로 잰 첫 측정** (셈하는 89케이스 중 81개가 실행됨): 68개 통과, 13개 실패. 실패 가운데 8개는 "unknowns" 없는 일상 요청에 함수가 로드된 것(interview, quiz, teach-me 각 영어·한국어, brainstorm 한국어, buy-in 한국어), 3개는 단어가 있는데 `unknowns` 없이 함수가 바로 로드된 것, 2개는 `unknowns`가 다른 함수(interview)를 고른 것이다. 다시 돌린 12개 가운데 11개가 2회 중 2회 실패였다.
- **지금의 게이트로 다시 잰 것** (실패했던 12개, 실행되지 않았던 8개, 나머지 trigger 20개 가운데 15개): 30개 통과, 2개 실패, 3개는 러너의 제한 시간을 넘겨 무효로 적혔으나 세션 기록에는 `unknowns`와 그 함수가 차례로 로드돼 있다. trigger 5개는 돌리지 못했다.
- **빗나간 것으로 세지 않는 것**: `unknowns로 계획 세워줘`(가족 행사, 의견이 갈리고 예산 미정)에서 `unknowns`가 tweakable-plan 대신 interview를 실행했다(2회 중 2회). 영어 `Use unknowns to help me get sign-off …`도 첫 측정에서 interview로 갔고 다시 돌리지 않았다. 두 요청 모두 함수를 지명하지 않았고, 첫 답 넷을 읽어 보니(2026-12-03) `unknowns`가 사용자만 답할 수 있는 것을 먼저 묻고 계획이나 문서는 답 뒤에 온다고 했으므로(넷 중 둘은 고른 함수를 말함), 빗나간 것으로 세지 않는다(소유자 결정 2026-12-02). `결재받을 수 있게 설득 문서 만들어줘`가 "unknowns" 없이 buy-in을 로드하는 것(3회 중 3회)도 세지 않는다: 이름표를 다른 말로 한 것으로 허용했다(소유자 결정 2026-12-02).
- **재지 않은 것**: 첫 측정에서 통과한 비코딩 17개·unknown-cell 3개·네거티브 28개는 지금의 게이트로 다시 돌리지 않았다. 이름표를 다른 말로 한 세 케이스도 지금의 게이트로는 돌리지 않았다. 경계 케이스(`What are the unknowns in this plan?`)는 한 번도 돌리지 않았다. 0.17.0과의 비교는 하지 않았다.

## 경계와 남은 위험

| # | 경계 | 상태 (1.0.0) |
|---|---------|-------------------|
| 1 | 함수 이름이 든 일상 문구("Quiz me", "인터뷰해줘") | **게이트로 해소.** 일곱 케이스가 게이트를 바꾼 뒤 아무것도 로드하지 않았다(각 1회) |
| 2 | 이름표를 다른 말로 한 것(`record a deviation`, 이름표의 한국어 번역) | **허용**(소유자 판정 2026-11-26). `결재받을 수 있게 설득 문서 만들어줘`가 buy-in을 시작하는 것도 허용이다(소유자 결정 2026-12-02, 3회 중 3회 로드) |
| 3 | 단어 "unknowns"를 보통 명사로 쓴 요청 | **역트리거 절로 해소.** `neg-word-1`~`-6` 여섯 케이스 모두 아무것도 로드하지 않았다(각 1회, 그중 하나는 첫 측정에서만 돌림) |
| 4 | `unknowns`가 어느 함수를 고르는가 | **본문의 판단.** description이 아니라 `unknowns` 본문의 표가 정한다. 빗나간 두 요청은 위 '측정' |
| 5 | tweakable-plan과 native plan mode | **경계는 본문에.** 바꿀 만한 결정이 없는 일에는 짧은 계획이 나온다(문턱 숫자는 없다) |
| 6 | 에이전트 independent-reviewer·unknowns-scout와 다른 워크플로의 리뷰어·조사 에이전트 | **해소(0.9.2), 문구 유지.** 두 description의 "only when the user names this agent or an unknowns skill … calls for it"와 "use the agent that workflow names"를 `tests/test_agent_descriptions.py`가 고정한다. 세 `neg-unnamed-*` 케이스는 첫 측정에서 통과했다 |
| 7 | 내장 `loop` 스킬 | **해당 없음.** 이 플러그인에 loop 스킬이 없다. `neg-interval-loop-does-not-fire-unknowns`는 첫 측정에서 통과했다 |

- 단독 업로드: 이름표 없는 함수 다섯은 `unknowns` 없이 설치하면 게이트가 참이 될 수 없다. README가 `unknowns`와 함께 올리라고 적는다.
- 스킬을 많이 설치해 스킬 목록 예산이 넘치는 경우는 1.0.0의 description으로 재지 않았다.
- [trigger-eval-v0.3.0.md](trigger-eval-v0.3.0.md)를 비롯한 `docs/trigger-eval-*.md`의 수치는 각 문서가 밝힌 버전의 description을 잰 값이다. 지금 상태의 측정치로 인용하지 않는다.
