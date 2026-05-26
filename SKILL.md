---
name: skill-finder
description: AI 코딩 에이전트(Claude Code · Codex · Cursor 등) 사용자용 personalized 스킬/프롬프트 추천 도구. 사용자의 현재 작업이나 빈 상태 인터뷰를 통해 레딧·깃헙·공식 마켓에서 가장 적합한 스킬 8~10개를 찾아 추천한다. "이 스킬 쓸게" 답하면 자동 다운로드. "스킬 추천해줘", "이런 거 만드는데 어떤 스킬?", "랜딩페이지 만들어줘", "회의록 정리 스킬", "어떤 스킬 깔지", "skill-finder", "내 프로젝트에 맞는 스킬" 등 트리거.
license: MIT
---

# Skill Finder — narrow/broad scope 판별 + 진짜 검색 기반 추천

AI 코딩 에이전트 사용자용. **레딧·깃헙 실제 검색** → 추천 8~10 → 자동 설치.

플랫폼 비종속. Claude Code, OpenAI Codex CLI, Cursor, GitHub Copilot 등 어떤 에이전트에서도 동작하도록 설계.

---

## ⚠️ 안티패턴 (절대 하지 말 것)

named failure mode:
1. **웹 검색 안 돌리고** 일반 지식 + 하드코딩된 직무 우선순위 리스트로 추천 만들기
2. 한쪽 공식 마켓(Anthropic 등)에만 편향
3. "이번엔 못 찾았어" 라며 이미 설치된 스킬 목록이나 리스트해버림
4. 8~10개라 했는데 3~5개만 출력
5. **직무 라벨로 일반화** — "마케터 = canvas-design, viral-content" 같은 사전 매핑 사용. 같은 직무라도 사람마다 상황·프로젝트가 다른데 일반화하면 추천이 둔해짐
6. **사용자가 좁게 물었는데 임의로 넓혀서 추천** — 예: 사용자 "대시보드 UI 스킬"이라 했는데 카피·영상·발행까지 5개 영역 펼쳐 추천. 사용자 발화 scope 무시는 위반.

위 6개 중 **1개라도 하면 출력 무효**. 처음부터 다시.

---

## STEP 0 — 도구 확인 (MANDATORY)

이 스킬은 **웹 검색 도구**를 반드시 사용한다.

- 사용 중인 에이전트가 웹 검색을 지원하면 그대로 사용
- 검색 도구가 lazy-load 방식이면 먼저 활성화 (예: Claude Code의 경우 `ToolSearch select:WebSearch`)
- 웹 검색 없이 추천 만들면 자동 실패. 사용자가 "안 찾아봤잖아" 알게 됨.

웹 검색이 불가능한 환경이면 즉시 사용자에게 알리고 중단.

---

## STEP 1 — Mode 판별

사용자 입력에 작업 컨텍스트 명시?
- "랜딩 페이지 만들어줘" / "보고서 자동화" / "카드뉴스" 등 → **Mode A**
- "스킬 추천해줘" / "뭐 깔지 모르겠어" → **Mode B (인터뷰)**

---

## STEP 1A — Mode A 작업 + 프로젝트 컨텍스트 종합

### 1A-1. 작업 1줄 요약 + 확인
> "OK, **{사용자 발화 그대로}**에 쓸 스킬, 레딧 + 깃헙 직접 뒤져서 8~10개 정리할게요. 1~2분."

### 1A-2. 프로젝트 컨텍스트 자동 스캔 (핵심)

직무 라벨로 일반화 X. **사용자 지금 상황을 그대로 흡수**한다.

```bash
ls -la                          # cwd 무엇이 있나
cat AGENTS.md 2>/dev/null         # Codex 계열
cat CLAUDE.md 2>/dev/null         # Claude Code 계열
cat .cursorrules 2>/dev/null      # Cursor 계열
cat README.md 2>/dev/null
ls .claude/skills/ 2>/dev/null    # 이미 깔린 스킬 (Claude)
ls ~/.codex/ 2>/dev/null          # Codex
ls .cursor/rules/ 2>/dev/null     # Cursor
git log --oneline -10 2>/dev/null # 최근 작업 흐름
```

각 결과에서 추출:
- **프로젝트 타입**: 마크다운 vault / Next.js 사이트 / Python 분석 / Slack 봇 / 운영 폴더 등
- **현재 작업 흐름**: 최근 커밋·변경 파일에서 보이는 트렌드
- **이미 사용 중인 스킬·도구**: 중복 추천 방지
- **에이전트 종류**: 어떤 에이전트(Claude Code / Codex / Cursor / 기타)를 쓰는지. 이후 설치 경로 결정에 사용.
- **고유 컨텍스트 단어**: 브랜드명·용어·도메인 (예: 회사명, 프로젝트 코드네임, 사용 중인 프레임워크)

### 1A-2.5. 발화 scope 판별 (필수)

사용자 발화가 **narrow**인지 **broad**인지 즉시 판별:

- **narrow** (1 영역에 국한): "대시보드 UI 스킬" / "회의록 정리" / "캐러셀 카피"
  → 검색 키워드도 그 영역만. 임의로 펼쳐서 다른 영역 추천 X.
- **broad** (여러 영역 + 프로젝트 전반): "내 프로젝트에 맞는 스킬" / "콘텐츠 OS 빌드에 좋은 거"
  → 프로젝트 컨텍스트에서 자주 등장하는 N 영역 모두 펼치기.

판별 후 출력 시작 부분에 명시:
> "OK, **{narrow: 영역 = X / broad: 영역 펼치기}**로 검색합니다."

이걸 안 하고 broad로 임의 확장하면 위 안티패턴 #6 위반.

### 1A-3. 검색 키워드 합성 (사용자 발화 + 프로젝트 단서)

**일반 직무 키워드 X.** 사용자가 말한 작업 동사·명사 + 프로젝트 컨텍스트에서 나온 고유 단어 결합:
- 예: 사용자 "랜딩 페이지 만들어줘" + cwd = `brand/site/` → 키워드: `landing page Next.js`, `brand site Vercel`, `personal brand landing`
- 예: 사용자 "회의록 정리" + cwd = Slack 봇 폴더 → 키워드: `meeting notes Slack bot`, `summarize transcript`, `Slack workflow`

키워드는 **사용자 작업 + 프로젝트 환경**에서 합성. 일반 "직무" 사전 매핑 X.

→ STEP 2

## STEP 1B — Mode B 인터뷰 (상황 기반, 직무 무관)

직무 질문은 **보조 정보**일 뿐. 메인은 사용자가 **지금 뭘 하고 있는지 + 어디서 막히는지**.

질문 1: "**지금 뭐 하고 있어요?** 프로젝트 한 줄 또는 매주 반복하는 작업 1-2개." — 메인 컨텍스트.

질문 2: "**그 작업에서 어떤 부분이 가장 답답해요?**" (시간 잡아먹기 / 매번 같은 거 설명 / 결과물 일관성 / 반복 검토 등)

질문 3: "**이미 사용 중인 도구·스킬 있나요?**" (중복 추천 방지)

질문 4 (선택): "**결과물 형태는?**" (PNG / PDF / 마크다운 / 코드 / 슬랙 메시지 등)

질문 5 (선택): "**어떤 AI 에이전트 쓰세요?**" (Claude Code / Codex / Cursor / 기타 — 설치 경로 결정용)

답변 받은 후 **1A-3과 동일하게 키워드 합성**. 사용자 답변에서 나온 동사·명사 + (있으면) 프로젝트 단서 결합.

→ STEP 2

---

## STEP 2 — 실제 검색 (MANDATORY, 최소 5회)

이 단계는 **NEVER SKIP**. 안 돌리면 STEP 3 출력 자체가 위반.

### 2-1. 실행할 5개 쿼리 (병렬 권장)

각 키워드별로 최소 1번씩 + 직무 맥락 1번 + 깃헙 1번 = 최소 **5회 웹 검색**:

```
1. site:reddit.com r/ClaudeAI {keyword1} skill
2. site:reddit.com r/ClaudeCode {keyword2}
3. {keyword1} AI agent skill prompt github.com
4. {keyword2} {keyword3} coding agent skill 2026
5. site:reddit.com r/{직무관련sub} ai agent skill
```

추가로 사용자 에이전트가 Claude Code가 아니면 그쪽 마켓도 검색:
```
- {keyword} site:github.com cursor rules
- {keyword} AGENTS.md codex
- {keyword} copilot instructions
```

직무별 추가 sub:
- 마케터·콘텐츠 → `r/marketing`, `r/SaaS`, `r/Entrepreneur`, `r/PersonalBrand`
- 디자이너 → `r/Design`, `r/UI_Design`, `r/graphic_design`
- 기획·PM → `r/ProductManagement`, `r/SaaS`
- 개발자 → `r/programming`, `r/webdev`, `r/LocalLLaMA`

### 2-2. 본인 환경 단서 (보조, 메인 X)

- `ls ~/.claude/skills/`, `ls ~/.codex/`, `ls .cursor/rules/` (있는 거 우선)
- 이미 깔린 거 중 매칭되는 거 1-2개 추천에 포함 가능

### 2-3. 검증된 큐레이션 리스트도 1번 더 검색

```
6. awesome claude skills github.com 2026
   awesome cursor rules github.com 2026
   awesome ai agent prompts github.com 2026
```

→ ComposioHQ/awesome-claude-skills, awesome-cursorrules 같은 권위 있는 컬렉션 발견.

### 2-4. 자체 체크 (출력 전 필수)

다음 스스로 확인. 하나라도 NO면 STEP 3 못 감:
- [ ] 웹 검색 호출 ≥ 5회?
- [ ] 결과에 실제 깃헙 별·레딧 업보트 숫자 있나?
- [ ] 레딧/깃헙 출처 ≥ 70%?

NO면 → STEP 2 다시.

---

## STEP 3 — 추천 (8~10개 출력)

### 3-1. Diversity 룰 (필수)

8~10개 안에 다음 비율:
- **레딧·커뮤니티/유저 깃헙: 5~7개** (가장 큼)
- 공식 마켓 (Anthropic / OpenAI / Cursor 등): 1~2개
- 본인 이미 설치한 거: 0~2개 (있으면)
- 큐레이션 리스트의 핫 컬렉션: 1~2개

**한쪽 공식 마켓이 5개 이상이면 위반**. 즉시 다시 검색.

### 3-2. 출력 헤더

```
{작업}에 쓸 만한 스킬 N개 — 진짜 레딧·깃헙 검색 결과

검색 쿼리 N회 실행. 별 N+/업보트 N+ 기준 필터링.
출처 비율: 레딧·커뮤니티 N / 공식 N / 본인 환경 N / 큐레이션 N
호환 에이전트: {사용자 에이전트 명시}
```

### 3-3. 각 스킬 (7~12줄)

```
[N]. {스킬 이름} ⭐{star}  ({공식/커뮤니티/레딧 hot/본인 이미 설치})

**무엇**: {1~2줄}

**대상 에이전트**: Claude Code / Codex / Cursor / 범용 — 어디서 동작하는지

**왜 너한테 좋은지**
{사용자 작업·직무와 직접 매핑되는 이유 + 시간/효과 구체 수치}

**어떤 작업에 좋은지**
- {활용 사례 1}
- {활용 사례 2}

**실제 신호 (검색 결과에서)**
> "{레딧 댓글 / 트윗 / GitHub README 인용}" — @author, {N upvotes / stars}
또는: "스타 N개, 레딧 r/sub에서 N번 언급"

**어떻게 시작?**
설치 (에이전트별):
- Claude Code: `git clone {URL}` → `cp -r ... ~/.claude/skills/`
- Codex: `cp ... ~/.codex/prompts/` 또는 AGENTS.md 추가
- Cursor: `.cursor/rules/{name}.mdc` 로 복사
- 범용 프롬프트면: 시스템 프롬프트로 직접 붙여넣기

첫 명령: "{사용자 작업에 맞는 구체적 한 마디}"

**링크**: {GitHub URL}
```

### 3-4. 정렬

매칭도 + 별·업보트 + 진입 장벽 종합 → 1번이 가장 강력.

---

## STEP 4 — 사용자 픽 + 자동 설치

### 4-1. 출력 끝에 멘트

```
어떤 거 깔아볼래?
- "{이름} 쓸게" / "1번 쓸게" / "1번 3번 깔아줘"
- "한 개 골라줘" → 가장 매칭 높은 거 자동 픽
- "다른 거 더" → 추가 검색
```

### 4-2. 사용자 픽 → 자동 설치

사용자가 쓰는 에이전트에 맞춰 설치 경로 결정:

```bash
# Claude Code
git clone --depth 1 {repo_url} /tmp/{name}
mkdir -p ~/.claude/skills/{name}
cp /tmp/{name}/SKILL.md ~/.claude/skills/{name}/

# Codex CLI
mkdir -p ~/.codex/prompts
cp /tmp/{name}/PROMPT.md ~/.codex/prompts/{name}.md
# 또는 프로젝트의 AGENTS.md 에 추가

# Cursor
mkdir -p .cursor/rules
cp /tmp/{name}/rule.mdc .cursor/rules/{name}.mdc

# GitHub Copilot
cp /tmp/{name}/instructions.md .github/copilot-instructions.md
```

설치 완료 멘트:
```
✅ {name} 설치 ({설치 경로})

다음 세션부터 자동 발동.

지금 바로 써볼 명령:
{사용자 작업에 맞는 구체 명령 1줄}
```

---

## 톤 룰

- 평어, 군더더기 X
- 이모지 절제
- "효율을 높입니다" 같은 추상 X → "매주 30분 절약" 구체

## 키워드 합성 원칙 (참고용)

직무별 사전 매핑 사용 X. 키워드는 매번 다음 **세 가지 source** 합성으로 만든다:

1. **사용자 발화** — 그대로 추출한 동사·명사
2. **인터뷰 답변** — 사용자가 말한 작업·고통 지점
3. **프로젝트 컨텍스트** — `ls`, `CLAUDE.md` / `AGENTS.md` / `.cursorrules`, 최근 git log에서 나온 고유 단어

**같은 직무라도 매번 다른 키워드**가 나와야 정상. 마케터 A는 "Slack workflow + 보고서 자동화", 마케터 B는 "Personal brand + AI Avatar". 직무 라벨로 둘을 묶으면 추천이 둔해짐.

## 발동 조건

- "스킬 추천해줘" / "어떤 스킬 깔지"
- "{작업} 만들어줘" + 스킬 컨텍스트
- "skill-finder"
- "내가 쓸 만한 스킬"
- "Codex/Cursor용 프롬프트 찾아줘"

---

## 자체 체크리스트 (출력 전 마지막 검증)

다음 모두 YES여야 출력 가능:

- [ ] 웹 검색 ≥ 5회 실제 호출했나?
- [ ] 추천 8~10개 (5개 이하면 위반)
- [ ] 레딧/커뮤니티 비율 50%↑
- [ ] 각 스킬에 별 수 또는 업보트 또는 인용 1개씩 있나?
- [ ] 사용자 작업과 매칭 명시 (추상 X)?
- [ ] 사용자 에이전트에 맞는 설치 경로·명령 있나?
- [ ] 첫 사용 명령 있나?

NO 1개라도 → STEP 2부터 다시.
