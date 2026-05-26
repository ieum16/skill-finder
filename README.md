# skill-finder (모델·툴 중립 버전)

AI 코딩 에이전트 사용자용 스킬·프롬프트 추천 + 자동 설치 도구. Claude Code · OpenAI Codex CLI · Cursor · GitHub Copilot 등 어떤 에이전트에서도 작동하도록 설계.

**무엇**: 사용자의 현재 작업·프로젝트 컨텍스트에 맞춰 레딧·깃헙·공식 마켓에서 적합한 스킬 8~10개를 찾아 추천. "이거 쓸게" 답하면 사용자 에이전트에 맞는 경로로 자동 설치.

## 설치

에이전트별 권장 경로:

### Claude Code

```bash
mkdir -p ~/.claude/skills/skill-finder && \
  curl -fsSL https://raw.githubusercontent.com/{YOUR_REPO}/skill-finder-codex/main/SKILL.md \
  -o ~/.claude/skills/skill-finder/SKILL.md
```

### OpenAI Codex CLI

방법 1 — 글로벌 프롬프트 저장:
```bash
mkdir -p ~/.codex/prompts
curl -fsSL https://raw.githubusercontent.com/{YOUR_REPO}/skill-finder-codex/main/SKILL.md \
  -o ~/.codex/prompts/skill-finder.md
```

방법 2 — 프로젝트 AGENTS.md 에 본문 붙여넣기:
- 본 레포의 [SKILL.md](./SKILL.md) 내용을 프로젝트 루트 `AGENTS.md` 에 추가.

### Cursor

```bash
mkdir -p .cursor/rules
curl -fsSL https://raw.githubusercontent.com/{YOUR_REPO}/skill-finder-codex/main/SKILL.md \
  -o .cursor/rules/skill-finder.mdc
```

### GitHub Copilot

본 레포의 [SKILL.md](./SKILL.md) 본문을 프로젝트의 `.github/copilot-instructions.md` 에 추가.

### Claude.ai 웹

1. 이 레포의 [SKILL.md](./SKILL.md) 다운로드
2. claude.ai → Settings → Capabilities → Skills → "+"
3. SKILL.md 업로드

### 그 외 에이전트

[SKILL.md](./SKILL.md) 본문을 시스템 프롬프트나 커스텀 인스트럭션에 붙여넣기.

## 사용

다음처럼 에이전트한테 말하면 자동 발동:
- "스킬 추천해줘"
- "랜딩페이지 만들어줘" (작업 명시)
- "내 프로젝트에 맞는 스킬 찾아줘"
- "skill-finder 써줘"
- "Codex용 프롬프트 찾아줘"

## 흐름

```
1. Mode 판별 (작업 명시 / 빈 상태 인터뷰)
2. 프로젝트 컨텍스트 자동 스캔 (cwd, AGENTS.md / CLAUDE.md / .cursorrules, git log)
3. 키워드 합성 (사용자 발화 + 인터뷰 + 프로젝트)
4. 레딧·깃헙 최소 5회 웹 검색
5. 추천 8~10개 (커뮤니티 5-7 / 공식 1-2 / 본인 환경 0-2)
6. "이거 쓸게" 답하면 에이전트별 경로로 자동 설치
```

## 핵심 원칙

- **에이전트 불문** — Claude Code, Codex, Cursor 어디서든 같은 추천 로직.
- **직무 라벨로 일반화 X** — 같은 마케터라도 사람마다 상황·프로젝트가 다름. 매번 다른 키워드 → 매번 다른 추천.
- **레딧·커뮤니티 우선** — 한쪽 공식 마켓에 편향되지 않도록 viral한 커뮤니티 스킬을 더 많이 노출.
- **자동 설치** — 추천에서 멈추지 않고 사용자가 고른 거 바로 적절한 경로에 깔아준다.

## 라이센스

MIT
