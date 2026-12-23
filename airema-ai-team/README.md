# AI 출근 스킬 3종 — 한마디("ㅅㅈㅎ")로 지시 보드에서 내 업무 찾아 실행

아이레마 AI 팀(구차장·채과장·제대리)이 각자 자기 자리에서 **"ㅅㅈㅎ"** 한마디만 치면,
노션 `📋 통합 업무 지시 보드`와 GitHub에서 자기 담당 업무를 스스로 조회·실행·보고하도록 만든 고정 지침 3종입니다.

> 이 폴더는 Claude Code 플러그인(`skills/`, `evals/`)과 별개인 **AI 팀 공용 지침 문서**입니다. 기존 플러그인 파일은 건드리지 않습니다.

## 호출어

- **기본 호출어**: `"ㅅㅈㅎ"` — `시작해`의 초성. 각 AI에게 이 한마디만 치면 출근 절차가 돈다.
- **보조 별칭**: `"시작해"` · `"업무 체크해"` · `"출근해"` — 자연어로 말해도 같은 절차가 돈다.
- **구차장(Claude Code)**: `/work` 명령도 그대로 쓸 수 있다.

## 전체 흐름

```text
대표님 (윤종훈)
   │  말 한 번으로 지시
   ▼
피대리 (Pickle · 허브)  ── 지시를 역할별로 쪼개 노션 보드에 등록
   ▼
📋 통합 업무 지시 보드 (노션)
   │   담당 · 상태 · 우선순위 · 마감일 · 연결·지시문
   ├── 담당=구차장(Claude)   ──▶ 구차장: "ㅅㅈㅎ" ─▶ 노션 조회 + GitHub agent:claude 이슈 ─▶ 실행 ─▶ 노션 본문·상태 + Drive/PR + 3줄 보고
   ├── 담당=채과장(ChatGPT)  ──▶ 채과장: "ㅅㅈㅎ" ─▶ 노션 조회 + 법인설립/글로벌 페이지 ─▶ 표·체크리스트 초안 ─▶ [피대리 취합용 요약] 블록
   └── 담당=제대리(Gemini)   ──▶ 제대리: "ㅅㅈㅎ" ─▶ 노션 조회 + 일본 우선 리서치 ─▶ 아이레마 트렌드분석/뉴스 아카이브 행 추가 ─▶ [오늘 핵심 3줄] 요약
   ▼
피대리 (07:23 자동 동기화 · 취합) ──▶ AI 뉴스 미니앱·노션 AI 뉴스 DB 반영, 대표님께 취합 보고
```

## 파일

| 파일 | 담당 AI | 범위 | 트리거 |
| --- | --- | --- | --- |
| [`gu-claude-check-board.md`](./gu-claude-check-board.md) | 구차장 (Claude Code) | 테크·제작부문 — 음원·영상·APP 제작 관리, `maista` 개발·GitHub 이슈, 푸른숲 유튜브 CCM | "ㅅㅈㅎ" / `/work` / 별칭 "시작해"·"업무 체크해"·"출근해" |
| [`chae-chatgpt-instructions.md`](./chae-chatgpt-instructions.md) | 채과장 (ChatGPT Project / Custom GPT) | 글로벌 마케팅 전략(일본 부문) + 🏛️ 법인설립 준비단 전담 PM | "ㅅㅈㅎ" / 별칭 "시작해"·"업무 체크해"·"출근해" |
| [`je-gemini-instructions.md`](./je-gemini-instructions.md) | 제대리 (Gemini Gem) | 정보·리서치 — 일본 최우선 AI 뉴스, 경쟁사, 문서 요약, 가사 뉘앙스 비교 | "ㅅㅈㅎ" / 별칭 "시작해"·"업무 체크해"·"출근해" |

## AI별 1회 세팅 위치

| AI | 어디에 넣나 | 방법 |
| --- | --- | --- |
| 구차장 (Claude Code) | 프로젝트 `CLAUDE.md` 또는 `~/.claude/CLAUDE.md` | `@airema-ai-team/gu-claude-check-board.md` 한 줄 추가(또는 내용 붙여넣기). Notion MCP 연결 + `gh auth status` 확인. Claude Code 스킬로 쓰려면 `~/.claude/skills/ai-team-board/SKILL.md`로 복사하고 frontmatter 추가 |
| 채과장 (ChatGPT) | ChatGPT Project → Instructions (또는 Custom GPT → Instructions) | `chae-chatgpt-instructions.md` 전체를 붙여넣기. Sources에 `🏛️ 법인설립 준비단`·`🌍 글로벌 마케팅 전략` 페이지 첨부(또는 Notion 커넥터 연결) |
| 제대리 (Gemini) | Gemini → Gems → New Gem → Instructions | `je-gemini-instructions.md` 전체를 붙여넣기. Google Workspace 연동이 되면 시트에 직접 append, 아니면 붙여넣기용 표 출력 |

## 공통 기준 (모든 AI에 동일)

- **대표자**: 윤종훈 — 최종 승인·방향 결정
- **허브**: 피대리 (Pickle) — 지시 분배, 메일·일정·시트·노션·정리 취합
- **제작한 음원·영상 대용량 파일은 PC에 저장하지 않고 Google Drive에 저장**
- **사실만 보고** — 미확인·미완료를 완료처럼 쓰지 않는다
- 비용 지출·계약·대외 발송 등 되돌리기 힘든 일은 각 AI가 임의로 하지 않고 "대표님 결정 필요 사항"으로 올린다

## 기준 ID / URL

| 대상 | 값 |
| --- | --- |
| 노션 허브 `🧭 피대리 허브 — 업무분장·지시 전파` | `43dac54e-2332-8152-b5bb-fd5a0050a52c` · https://app.notion.com/p/43dac54e23328152b5bbfd5a0050a52c |
| 노션 보드 `📋 통합 업무 지시 보드` data source | `43dac54e-2332-813c-9efd-000b8264ef64` |
| 보드 속성 | `업무명` · `영역` · `우선순위`(높음/보통/낮음) · `담당` · `상태`(Not started/In progress/Done) · `연결·지시문` · `마감일` |
| `담당` 옵션 | 피대리 · 구차장(Claude) · 채과장(ChatGPT) · 제대리(Gemini) · 대표님 · 이정화 이사 · 외부/협업 |
| `🏛️ 법인설립 준비단 (전담: 채과장)` | https://app.notion.com/p/43fac54e233281699133d0fa6f10fbb7 |
| `🌍 글로벌 마케팅 전략` | https://app.notion.com/p/43eac54e2332810585bfe417eef49b05 |
| `[유튜브·CCM] 푸른숲 유튜브` | https://app.notion.com/p/43dac54e233281e4b8c2e153dd85bf40 |
| `[유튜브·음원] 아이레마 뮤직 유튜브` | https://app.notion.com/p/43dac54e2332812ba35dc1cb6754a356 |
| 노션 AI 뉴스 DB `📰 아이레마 AI 뉴스 브리핑` | `43eac54e-2332-81f3-b57c-f5532b95b33c` |
| GitHub 코드/이슈 저장소 | `yunjonghoon/maista` — 라벨 `agent:claude`, `agent:pickle`, `priority:high` |
| 구글 시트 `아이레마 트렌드분석` | `1wfgew4bsAN3nsm22o6PNogj_0e23yY-yoALCHfz-F80` · 탭 `뉴스 아카이브` |
| `뉴스 아카이브` 헤더 (A~K) | 발행일 · 기사 제목 · 출처 · 주제 · 원문 URL · 기사 핵심 사실 · 핵심 수치 · 관련 사업 · AI.REMA 시사점 · MAISTA 시사점 · 검증·유의사항 |

## 유지보수

- 보드의 속성 이름이나 담당 옵션 이름이 바뀌면 각 파일 맨 위 **"기준 정보"** 표만 고치면 된다.
- 노션에는 같은 내용이 `🧭 피대리 허브 — 업무분장·지시 전파` 하위 페이지 **`⚡ AI 출근 스킬 3종 (한마디 실행)`** 으로 정리되어 있다. 복사해 붙여넣을 코드 블록 3개도 그 페이지에 있다.
