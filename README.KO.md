# FPT: AI를 위한 제1원리 사고

[![에이전트 스킬](https://img.shields.io/badge/agent-skill-1f3b73?style=flat-square)](skills/fpt/SKILL.md)
[![MIT 라이선스](https://img.shields.io/github/license/Protocol314/FPT?style=flat-square&color=5b74a8)](LICENSE)
[![GitHub 스타](https://img.shields.io/github/stars/Protocol314/FPT?style=flat-square&logo=github&color=111111)](https://github.com/Protocol314/FPT/stargazers)

[![FPT. 제1원리 사고. 확인된 사실 위에 쌓은 AI의 답.](fpt-og.png)](https://protocol314.github.io/FPT/)

[English](README.md)

FPT는 AI가 흔한 조언을 되풀이하지 않고, 확인된 사실에서부터 답을 쌓아 올리게 하는 스킬입니다. 개인적인 고민, 막힌 문제, 프로젝트, 과제, 되돌리기 어려운 결정에 쓸 수 있습니다.

스킬은 파일 하나로 되어 있습니다: [`skills/fpt/SKILL.md`](skills/fpt/SKILL.md). 본문은 영어지만, AI는 질문한 언어로 답합니다. 한국어로 물으면 한국어로 답합니다.

## AI용으로 다시 만든 이유

제1원리 사고는 원래 사람을 위한 방법입니다. AI는 한계가 다르기 때문에 그에 맞게 고쳤습니다.

| 사람에게는 | FPT를 쓰는 AI에게는 |
|---|---|
| 집중력이 한정돼 있으니 큰 문제에만 쓰고, 나눈 조각도 하나씩 살핀다 | 서로 독립된 원인, 선택지, 프로젝트 작업은 동시에 진행한다 |
| 계획이 가장 크게 기대는 믿음 하나를 시험한다 | 여러 작업이 함께 기대는 믿음을 먼저 시험하고, 그다음 작업마다 따로 확인을 거친다 |
| 직접 확인한 것만 사실로 친다 | 학습으로 기억하는 내용은 확인하기 전까지 전해 들은 말로 취급한다 |
| 기본적인 질문을 하기가 어색하다 | AI의 약점은 쉽게 맞장구치는 것이다. 전제가 의심스러우면 묻고, 새로운 사실이나 더 나은 논리가 있을 때만 답을 바꾼다 |
| 이유가 사라진 규칙은 버린다 | 똑같이 하되, 이유를 찾지 못한 규칙은 '사라진 것'이 아니라 '모르는 것'으로 둔다 |

한꺼번에 많이 진행한다고 결과가 더 정확해지지는 않습니다. 그래서 FPT는 분야마다 무엇을 진짜 확인으로 인정할지 정해 두었습니다. 코드는 실제로 돌려 보고, 자료는 원문을 열어 보고, 사업 아이디어는 누군가 정말 돈을 내는지 봅니다. 확인하지 못한 것은 확인하지 못했다고 밝힙니다.

AI가 일을 몇 갈래로 벌이든 사용자의 집중력은 한 사람 몫입니다. 그래서 돌려주는 것은 추천 하나와 다음 행동 하나입니다.

## 작동 방식

1. **목표**: 해결책을 언급하지 않고 원하는 바를 적습니다.
2. **분류**: 믿고 있는 것을 확인됨, 사용자가 겪은 일, AI의 기억, 추측으로 나눕니다.
3. **파고들기**: 이유를 거듭 묻고, 문제를 쪼개고, 진짜 한계와 관행을 구분합니다.
4. **다시 짓기**: 사실만으로 선택지를 만든 뒤 기존 방식과 비교합니다.
5. **시험**: 답 전체를 떠받치는 믿음을 확인합니다. 바로 확인할 수 없으면 현실에서 작게 시험해 봅니다.

사소한 일상 질문에는 이 과정을 거치지 않고 평소처럼 답합니다.

## 설치

### 모든 AI 채팅

[`SKILL.md`](skills/fpt/SKILL.md) 내용을 복사해 채팅창에 붙여넣고, 그 아래에 한국어로 질문을 적습니다.

### Claude Code, Codex 등 코딩 에이전트

```bash
npx skills add Protocol314/FPT -g
```

현재 프로젝트에만 설치하려면 `-g`를 빼면 됩니다.

### 직접 설치

macOS, Linux:

```bash
git clone https://github.com/Protocol314/FPT.git
mkdir -p ~/.claude/skills
cp -r FPT/skills/fpt ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/Protocol314/FPT.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force FPT\skills\fpt "$HOME\.claude\skills\"
```

위 경로는 Claude Code 기준입니다. Codex에서는 `~/.agents/skills`를 쓰세요.

### Claude 앱

`skills/fpt` 폴더를 ZIP으로 압축한 뒤 Customize > Skills에서 업로드합니다. 코드 실행 기능이 켜져 있어야 합니다.

## 사용법

Claude Code에서는 `/fpt`, Codex에서는 `$fpt` 뒤에 질문을 적습니다. 요청이 스킬과 맞으면 알아서 실행되기도 합니다.

```text
/fpt 다들 석사는 있어야 한다는데, 회사를 그만두고 대학원에 가야 할까요?
/fpt 재고 수량이 자꾸 틀려요. 동업자는 2월까지 ERP를 도입하자고 합니다.
/fpt 이 페이지가 느려요. DB 때문인 것 같으니 캐시를 붙여 주세요.
/fpt 과제 안내문입니다. 어떤 방향으로 할지 같이 정해 주세요.
```

## 한계

- 웹 검색이나 도구를 쓸 수 없는 환경에서는 AI가 외부 사실을 확인하지 못합니다. 이때는 무엇을 확인하지 못했는지 알려 주도록 했습니다.
- 건강, 법률, 안전 문제에서는 최신 공식 자료와 전문가 확인을 요구합니다. FPT가 이를 대신하지는 않습니다.
- 스킬은 AI의 사고 방향을 잡아 줄 뿐 정답을 보장하지 않습니다. 중요한 내용은 직접 확인하세요.

## 출처

*How to Use First Principles Thinking to Solve Any Problem*이라는 그림 안내서의 방법을 바탕으로 했습니다. 스킬 본문은 새로 썼고 AI에 맞게 고쳤습니다. 안내서 원본 이미지는 이 저장소에 넣지 않았습니다.
