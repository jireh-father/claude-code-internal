# Claude Code 내부 동작 방식 분석

> 이 문서는 Claude Code CLI 에이전트가 자신의 환경을 관찰하여 정리한 것입니다.
> 실제 소스 코드를 본 것이 아니라 **시스템 프롬프트, 도구 정의, 런타임 동작**에서 추론한 내용입니다.
> 확실한 것과 추론을 구분하여 표기합니다.

---

## 1. 전체 아키텍처

```
┌─────────────────────────────────────────────────────────┐
│                    Claude Code CLI                       │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │              메인 에이전트 루프                     │    │
│  │                                                   │    │
│  │  while (not done) {                               │    │
│  │    1. 시스템 프롬프트 동적 조합                      │    │
│  │    2. 도구 목록 필터링 (모드에 따라)                  │    │
│  │    3. Claude API 호출 (프롬프트 + 히스토리 + 도구)    │    │
│  │    4. 응답이 도구 호출이면 → 실행 → 결과 추가 → 1번  │    │
│  │    5. 응답이 텍스트면 → 유저에게 출력 → 대기          │    │
│  │  }                                                │    │
│  └─────────────────────────────────────────────────┘    │
│                         │                                │
│            ┌────────────┼────────────┐                   │
│            ▼            ▼            ▼                   │
│     ┌──────────┐ ┌──────────┐ ┌──────────┐              │
│     │서브에이전트A│ │서브에이전트B│ │서브에이전트C│              │
│     │(독립 컨텍스트)│ │(독립 컨텍스트)│ │(독립 컨텍스트)│             │
│     └──────────┘ └──────────┘ └──────────┘              │
└─────────────────────────────────────────────────────────┘
```

- **LangGraph 같은 워크플로우 그래프 아님**
- **ReAct 스타일 에이전트 루프** - 모델 자체가 매 턴마다 행동 결정
- 모든 "지능"은 Claude 모델에서 나오며, 오케스트레이션 코드는 최소한

---

## 2. 시스템 프롬프트 구성 (관찰된 순서)

매 API 호출 시 시스템 프롬프트가 동적으로 조합됩니다. 관찰된 구성 요소와 순서:

```
시스템 프롬프트
│
├── [1] 기본 시스템 프롬프트 (Base System Prompt)
│   ├── 역할 정의: "You are Claude Code, Anthropic's official CLI for Claude"
│   ├── 보안 정책 (OWASP, 인젝션 방지 등)
│   ├── 작업 수행 가이드라인
│   ├── 도구 사용 규칙
│   ├── 톤 & 스타일
│   ├── Git 커밋/PR 워크플로우
│   └── 기타 행동 지침
│
├── [2] 도구 정의 (Tool Definitions)
│   ├── 빌트인 도구 (Read, Edit, Write, Bash, Grep, Glob 등)
│   ├── 시스템 도구 (Task, EnterPlanMode, ExitPlanMode 등)
│   └── MCP 도구 (playwright 등 외부 연결)
│
├── [3] 환경 정보 (Environment)
│   ├── 작업 디렉토리
│   ├── 플랫폼 (darwin)
│   ├── 쉘 (zsh)
│   ├── OS 버전
│   ├── 모델 정보 (claude-opus-4-6)
│   └── Git 상태 스냅샷
│
├── [4] <system-reminder> 주입 계층
│   │
│   ├── [4-1] Hook 결과
│   │   └── "SessionStart:startup hook success: Success"
│   │
│   ├── [4-2] 스킬 목록 (Available Skills)
│   │   └── 사용 가능한 스킬 이름 + 설명 나열
│   │
│   ├── [4-3] CLAUDE.md 내용
│   │   ├── 글로벌: ~/.claude/CLAUDE.md (유저 전역 설정)
│   │   ├── 프로젝트: {project}/CLAUDE.md (프로젝트 설정)
│   │   └── auto-memory: ~/.claude/projects/{id}/memory/MEMORY.md
│   │
│   ├── [4-4] 모드별 프롬프트 조각 (동적)
│   │   ├── Plan Mode 진입 시: "You are in plan mode..."
│   │   └── Plan Mode 퇴장 시: "You have exited plan mode..."
│   │
│   └── [4-5] Git 상태
│       ├── 현재 브랜치
│       ├── 메인 브랜치
│       ├── 변경 상태
│       └── 최근 커밋
│
└── [5] 대화 히스토리 (Conversation History)
    └── 이전 턴의 유저 메시지 + 어시스턴트 응답 + 도구 결과
```

### 확실 vs 추론

| 항목 | 확실도 |
|---|---|
| system-reminder로 주입되는 내용 | **확실** (직접 보임) |
| 기본 시스템 프롬프트 내용 | **확실** (직접 보임) |
| 조합 순서 | **추론** (관찰 기반, 정확한 순서는 다를 수 있음) |
| 동적 조합 메커니즘 | **추론** (모드 전환 시 프롬프트가 바뀌는 것에서 유추) |

### 2.1 각 계층의 구분자 (Delimiter) 방식

프롬프트의 큰 항목들은 **단일 포맷이 아니라 4가지 구분자가 혼용**됩니다.
각 구분자가 다른 출처/계층의 콘텐츠를 구분하는 데 사용됩니다.

#### (1) 시스템 프롬프트 내부 → 마크다운 `#` 헤더

```
# System
 - All text you output outside of tool use...

# Doing tasks
 - The user will primarily request you to perform...

# Executing actions with care
Carefully consider the reversibility...

# Using your tools
 - Do NOT use the Bash to run commands...

# Tone and style
# auto memory
# Environment
# Options
# Plan mode with options
```

전부 **H1 (`#`) 레벨**. 시스템 프롬프트 본문 안에서는 마크다운 헤더가 유일한 구분자.

#### (2) 도구 정의 → XML `<functions>` + JSON

```xml
<functions>
<function>{"name": "Bash", "description": "...", "parameters": {...}}</function>
<function>{"name": "Read", "description": "...", "parameters": {...}}</function>
...40개+
</functions>
```

시스템 프롬프트 본문과 완전히 다른 포맷. `<functions>` XML 태그가 전체를 감싸고, 각 도구는 `<function>` 안에 JSON 객체로 정의.

#### (3) 동적 주입 콘텐츠 → XML `<system-reminder>` 태그

```xml
<system-reminder>
SessionStart:compact hook success: Success
</system-reminder>

<system-reminder>
SessionStart hook additional context: <EXTREMELY_IMPORTANT>
...스킬 내용...
</EXTREMELY_IMPORTANT>
</system-reminder>

<system-reminder>
As you answer the user's questions, you can use the following context:
# claudeMd
Contents of ~/.claude/CLAUDE.md (user's private global instructions):
...
Contents of {project}/CLAUDE.md (project instructions):
...
Contents of .../MEMORY.md (user's auto-memory):
...
</system-reminder>
```

`<system-reminder>` 태그 안에서 하위 항목은 **텍스트 레이블**로 구분:
- `Contents of /path/CLAUDE.md (설명):` → CLAUDE.md 파일 경계
- `# claudeMd` → 마크다운 헤더 (태그 안에서 중첩 사용)
- `<EXTREMELY_IMPORTANT>` → 강조용 내부 XML 태그 중첩

#### (4) Git 상태 → 커스텀 레이블 접두사

```
gitStatus: This is the git status at the start of the conversation.
Current branch: dev
Main branch: main
Status:
 M app/services/agent.py
Recent commits:
d8216ac Add async image analysis...
```

`gitStatus:` 라는 평문 레이블로 시작.

#### 구분자 유형 종합 매핑

```
전체 프롬프트
│
├── [시스템 프롬프트 본문]     ← 마크다운 # 헤더로 섹션 구분
│   ├── # System
│   ├── # Doing tasks
│   ├── # Executing actions with care
│   ├── # Using your tools
│   └── # ... (기타 섹션)
│
├── [도구 정의]              ← <functions> + <function> XML + JSON
│   └── <function>{JSON}</function> × 40+
│
├── [system-reminder #1]    ← <system-reminder> XML 태그
│   └── Hook 결과 (평문)
│
├── [system-reminder #2]    ← <system-reminder> XML 태그
│   └── <EXTREMELY_IMPORTANT> (내부 XML 중첩)
│       └── 스킬 전체 내용
│
├── [system-reminder #3]    ← <system-reminder> XML 태그
│   ├── "# claudeMd" (마크다운 헤더)
│   ├── "Contents of ~/.claude/CLAUDE.md" (텍스트 레이블)
│   ├── "Contents of {project}/CLAUDE.md" (텍스트 레이블)
│   └── "Contents of .../MEMORY.md" (텍스트 레이블)
│
├── [system-reminder #4]    ← <system-reminder> XML 태그
│   └── 스킬 목록 (마크다운 불릿 리스트)
│
├── gitStatus: ...           ← 커스텀 레이블 접두사
│
└── [대화 히스토리]           ← 메시지 배열 (API messages 필드)
```

| 구분 대상 | 구분자 방식 | 예시 |
|---|---|---|
| 시스템 프롬프트 내부 섹션 | **마크다운 `#` 헤더** | `# Doing tasks` |
| 도구 정의 영역 | **XML `<functions>` + JSON** | `<function>{...}</function>` |
| 동적 주입 콘텐츠 | **XML `<system-reminder>`** | `<system-reminder>...</system-reminder>` |
| CLAUDE.md 파일 경계 | **텍스트 레이블** | `Contents of /path/CLAUDE.md (project instructions):` |
| 강조 구간 | **중첩 XML `<EXTREMELY_IMPORTANT>`** | 스킬 내용 감싸기 |
| Git 상태 | **커스텀 레이블 접두사** | `gitStatus:` |
| 스킬 목록 항목 | **마크다운 불릿** | `- brainstorming: ...` |

#### 이 혼합 포맷의 의미

마크다운 하나로 통일하지 않은 이유 (추론):

- **XML 태그**(`<functions>`, `<system-reminder>`)는 **파싱 가능한 경계**를 만든다 → 시스템이 프로그래밍적으로 주입/제거/필터링 가능
- **마크다운 헤더**는 **모델의 어텐션이 잘 인식하는 포맷** → 사람용 문서와 동일한 구조화 효과
- **JSON Schema**는 **도구 호출 시 구조화된 출력**을 유도 → API 표준 포맷
- **텍스트 레이블**은 **동적 콘텐츠의 출처 표시** → `Contents of /path:` 형태

각 구분자가 다른 목적을 담당하므로 혼용이 합리적.

---

## 3. 도구(Tools) 시스템

### 3.1 도구 분류

모든 도구는 Claude API의 tool use 기능으로 제공됩니다. 각 도구는 name, description, JSON Schema 파라미터로 정의됩니다.

```
도구 (Tools)
│
├── 파일 조작 도구
│   ├── Read          - 파일 읽기 (이미지, PDF, 노트북 지원)
│   ├── Edit          - 파일 부분 수정 (old_string → new_string)
│   ├── Write         - 파일 전체 쓰기/생성
│   ├── NotebookEdit  - Jupyter 노트북 셀 편집
│   ├── Glob          - 파일 패턴 검색 (find 대체)
│   └── Grep          - 내용 검색 (ripgrep 기반)
│
├── 실행 도구
│   └── Bash          - 쉘 명령 실행 (타임아웃 최대 10분)
│
├── 에이전트 도구
│   ├── Task          - 서브에이전트 생성 (상세는 섹션 6 참조)
│   ├── TaskOutput    - 백그라운드 서브에이전트 결과 확인
│   └── TaskStop      - 백그라운드 작업 중단
│
├── 모드 전환 도구
│   ├── EnterPlanMode - 플래닝 모드 진입
│   └── ExitPlanMode  - 플래닝 모드 종료 (유저 승인 요청)
│
├── 태스크 관리 도구
│   ├── TaskCreate    - 할 일 생성
│   ├── TaskUpdate    - 할 일 상태 업데이트
│   ├── TaskGet       - 할 일 상세 조회
│   └── TaskList      - 할 일 목록 조회
│
├── 소통 도구
│   ├── AskUserQuestion - 유저에게 질문 (선택지 제공)
│   └── Skill           - 스킬 호출
│
├── 웹 도구
│   ├── WebFetch      - URL 내용 가져오기
│   └── WebSearch     - 웹 검색
│
├── 기타
│   └── EnterWorktree - Git worktree 생성 및 전환
│
└── MCP 도구 (외부 연결, 섹션 5 참조)
    └── playwright__browser_* (20개+)
```

### 3.2 도구 정의 구조

각 도구는 이런 형태로 제공됩니다 (관찰 기반):

```json
{
  "name": "Bash",
  "description": "Executes a given bash command...
    IMPORTANT: This tool is for terminal operations...
    DO NOT use it for file operations...

    # Committing changes with git
    Git Safety Protocol:
    - NEVER update the git config
    - NEVER run destructive git commands...
    (... 커밋 워크플로우 전체 ...)
    (... PR 생성 워크플로우 전체 ...)
    ",
  "parameters": {
    "type": "object",
    "properties": {
      "command": {
        "type": "string",
        "description": "The command to execute"
      },
      "description": {
        "type": "string",
        "description": "Clear, concise description of what this command does...
          For simple commands, keep it brief (5-10 words):
          - ls → \"List files in current directory\"
          - git status → \"Show working tree status\"
          For commands that are harder to parse..."
      },
      "timeout": {
        "type": "number",
        "description": "Optional timeout in milliseconds (max 600000)"
      },
      "run_in_background": {
        "type": "boolean",
        "description": "Set to true to run this command in the background..."
      }
    },
    "required": ["command"]
  }
}
```

#### 핵심 포인트: 전부 매 턴마다 전송됨

도구 정의(description + 파라미터 스키마 전체)는 **매 API 호출마다 전부 포함**됩니다.
"등록해두고 필요할 때 가져오는" 게 아니라, 매번 전부 보내는 구조.

```
API 호출 구조:
{
  "system": "시스템 프롬프트 텍스트",
  "tools": [                    ← 매 호출마다 전체 도구 정의 포함
    { name, description, parameters },   ← 도구 1
    { name, description, parameters },   ← 도구 2
    ...40개+                              ← 전부
  ],
  "messages": [ 대화 히스토리 ]
}
```

#### 도구별 description 규모 (추정)

| 도구 | description 규모 | 포함 내용 |
|---|---|---|
| **Bash** | ~2,000 토큰 | git 안전 프로토콜, 커밋/PR 워크플로우 |
| **Task** | ~1,500 토큰 | 서브에이전트 8종 설명, 사용 규칙 |
| **TodoWrite** | ~1,500 토큰 | 사용 시점 판단, 예시 5개 |
| **Edit** | ~400 토큰 | 사용 규칙, 주의사항 |
| **Read** | ~500 토큰 | 파일 타입별 처리, 제한사항 |
| **Playwright MCP** 20개+ | 각 ~100 토큰 | 파라미터 설명 |
| 기타 도구 10개+ | 각 ~200 토큰 | |
| **합계** | **~10,000-15,000 토큰** | |

**도구의 `description`이 단순한 설명이 아니라 사용 가이드라인 전체**를 포함합니다.
각 파라미터의 `description`도 단순 타입 설명이 아니라 사용법과 예시를 포함.
이 방식으로 도구 자체가 "워크플로우 가이드" 역할을 합니다.

### 3.3 도구 사용 우선순위 (시스템 프롬프트에 명시)

```
파일 읽기    → Read (cat/head/tail 사용 금지)
파일 수정    → Edit (sed/awk 사용 금지)
파일 생성    → Write (echo > 사용 금지)
파일 검색    → Glob (find/ls 사용 금지)
내용 검색    → Grep (grep/rg 사용 금지)
쉘 명령      → Bash (위에 해당하지 않는 경우만)
복잡한 탐색  → Task (Explore 에이전트)
```

---

## 4. 스킬(Skills) 시스템

### 4.1 스킬이란

스킬은 **특정 작업에 대한 사전 정의된 프롬프트 템플릿**입니다.
Skill 도구로 호출하면 해당 스킬의 내용이 대화 컨텍스트에 로드됩니다.

```
유저 메시지 수신
    │
    ▼
스킬 해당 여부 판단 (1%라도 해당하면 호출)
    │
    ▼
Skill 도구 호출 → 스킬 내용이 컨텍스트에 주입
    │
    ▼
주입된 스킬 지침을 따라 작업 수행
```

### 4.2 관찰된 스킬 목록 및 분류

```
스킬 (Skills)
│
├── 프로세스 스킬 (HOW to approach)
│   ├── brainstorming              - 창의적 작업 전 필수
│   ├── systematic-debugging       - 버그 발견 시
│   ├── test-driven-development    - 구현 전 TDD
│   ├── writing-plans              - 스펙 기반 계획 수립
│   ├── executing-plans            - 계획 실행
│   └── verification-before-completion - 완료 전 검증
│
├── 실행 스킬 (HOW to execute)
│   ├── dispatching-parallel-agents  - 병렬 서브에이전트 작업
│   ├── subagent-driven-development  - 서브에이전트 기반 개발
│   ├── using-git-worktrees          - Git worktree 격리
│   └── frontend-design              - 프론트엔드 UI 생성
│
├── 리뷰 스킬
│   ├── code-review                  - PR 코드 리뷰
│   ├── requesting-code-review       - 리뷰 요청
│   ├── receiving-code-review        - 리뷰 피드백 수용
│   └── finishing-a-development-branch - 브랜치 완료 처리
│
├── 플래닝 스킬
│   ├── planning-with-files:plan     - 파일 기반 플래닝 시작
│   └── planning-with-files:status   - 플래닝 진행 상태
│
├── 유틸리티 스킬
│   ├── writing-skills               - 새 스킬 작성
│   ├── using-superpowers            - 스킬 사용법 (메타)
│   └── keybindings-help             - 키바인딩 설정
│
└── 외부 스킬
    ├── claude-hud:setup             - HUD 설정
    ├── claude-hud:configure         - HUD 옵션 설정
    ├── ralph-loop:ralph-loop        - Ralph Loop 시작
    └── ralph-loop:help              - Ralph Loop 도움말
```

### 4.3 스킬 vs 도구 차이점

| | 도구 (Tool) | 스킬 (Skill) |
|---|---|---|
| 본질 | 실행 가능한 함수 | 프롬프트 템플릿 |
| 호출 방식 | 모델이 직접 호출 | Skill 도구를 통해 간접 호출 |
| 결과 | 실행 결과 반환 | 컨텍스트에 지침 주입 |
| 상태 | stateless | stateless |
| 예시 | `Read("file.py")` → 파일 내용 | `Skill("brainstorming")` → 브레인스토밍 절차 주입 |

### 4.4 스킬의 주입 위치 (3곳)

스킬은 전체 프롬프트에서 **3가지 다른 위치**에 존재합니다:

#### (1) 스킬 목록 → 시스템 프롬프트 (system-reminder)

사용 가능한 스킬 **이름 + 설명만** 매 턴 항상 주입됩니다:

```
<system-reminder>
The following skills are available for use with the Skill tool:
- brainstorming: You MUST use this before any creative work...
- systematic-debugging: Use when encountering any bug...
- ...
</system-reminder>
```

위치: 시스템 프롬프트 → [4] system-reminder 주입 계층 → [4-2] 스킬 목록

#### (2) 사전 로드 스킬 내용 → 시스템 프롬프트 (Hook 결과)

`using-superpowers` 같은 핵심 스킬은 **SessionStart Hook**을 통해
스킬의 **전체 내용**이 시스템 프롬프트에 직접 주입됩니다:

```
<system-reminder>
SessionStart hook additional context: <EXTREMELY_IMPORTANT>
You have superpowers.
**Below is the full content of your 'superpowers:using-superpowers' skill:**
...전체 스킬 내용...
</EXTREMELY_IMPORTANT>
</system-reminder>
```

위치: 시스템 프롬프트 → [4] system-reminder 주입 계층 → [4-1] Hook 결과

#### (3) 호출된 스킬 내용 → 대화 히스토리 (tool result)

Skill 도구를 호출하면 스킬 내용이 **대화 히스토리의 도구 결과**로 들어옵니다:

```
대화 히스토리
├── 유저: "이 버그 고쳐줘"
├── 어시스턴트: [Skill("systematic-debugging") 도구 호출]
├── 도구 결과: "== systematic-debugging 스킬 전체 내용 =="  ← 여기
├── 어시스턴트: "디버깅 스킬을 사용하여 접근하겠습니다..."
└── ...
```

위치: 시스템 프롬프트가 **아님** → 대화 히스토리에 위치

#### 전체 프롬프트에서의 스킬 위치 요약

```
시스템 프롬프트
├── [1] 기본 시스템 프롬프트
├── [2] 도구 정의
├── [3] 환경 정보
├── [4] <system-reminder> 주입 계층
│   ├── [4-1] Hook 결과
│   │   └── ★ 사전 로드 스킬 전체 내용 (using-superpowers 등)
│   ├── [4-2] ★ 스킬 목록 (이름 + 설명만)
│   ├── [4-3] CLAUDE.md
│   ├── [4-4] 모드별 프롬프트
│   └── [4-5] Git 상태
│
대화 히스토리
├── 유저 메시지
├── Skill 도구 호출
├── ★ 호출된 스킬 전체 내용 (tool result)
└── ...
```

| 구분 | 위치 | 타이밍 | 내용 |
|---|---|---|---|
| 스킬 **목록** | 시스템 프롬프트 [4-2] | 항상 존재 | 이름 + 설명 |
| 사전 로드 스킬 | 시스템 프롬프트 [4-1] | 세션 시작 시 | 전체 내용 |
| 호출된 스킬 | 대화 히스토리 (tool result) | Skill 도구 호출 시 | 전체 내용 |

### 4.5 유저 호출 방식

유저가 `/commit` 같이 슬래시 명령을 입력하면 → Skill 도구로 해당 스킬을 호출.
스킬의 내용이 `<command-name>` 태그로 주입되어 지침을 따르게 됨.

---

## 5. MCP (Model Context Protocol)

### 5.1 MCP란

외부 서비스를 도구로 연결하는 프로토콜. 현재 환경에서 관찰된 MCP:

```
MCP 서버: plugin_playwright_playwright
│
└── 제공 도구들 (네이밍 패턴: mcp__{server}__{tool_name})
    ├── browser_navigate     - URL 이동
    ├── browser_click        - 클릭
    ├── browser_type         - 텍스트 입력
    ├── browser_snapshot     - 접근성 스냅샷 (DOM 구조)
    ├── browser_take_screenshot - 스크린샷
    ├── browser_evaluate     - JavaScript 실행
    ├── browser_fill_form    - 폼 입력
    ├── browser_tabs         - 탭 관리
    ├── browser_network_requests - 네트워크 요청 조회
    ├── browser_console_messages - 콘솔 메시지
    ├── browser_press_key    - 키 입력
    ├── browser_hover        - 호버
    ├── browser_drag         - 드래그 앤 드롭
    ├── browser_select_option - 드롭다운 선택
    ├── browser_file_upload  - 파일 업로드
    ├── browser_handle_dialog - 다이얼로그 처리
    ├── browser_wait_for     - 대기
    ├── browser_navigate_back - 뒤로가기
    ├── browser_resize       - 브라우저 크기 조절
    ├── browser_close        - 브라우저 닫기
    ├── browser_install      - 브라우저 설치
    └── browser_run_code     - Playwright 코드 실행
```

### 5.2 MCP 도구가 시스템에 통합되는 방식

```
MCP 서버 프로세스 ←──stdio/SSE──→ Claude Code CLI ──→ 도구 목록에 추가
                                                         │
                                                         ▼
                                            빌트인 도구와 동일하게 취급
                                            (모델이 자유롭게 선택 가능)
```

MCP 도구는 빌트인 도구와 **동일한 방식으로** 도구 목록에 포함됩니다.
모델 입장에서 `Read`를 호출하나 `mcp__playwright__browser_click`을 호출하나 차이 없음.

---

## 6. 서브에이전트 (Task Tool) 시스템

### 6.1 서브에이전트 유형

```
서브에이전트 유형 (subagent_type)
│
├── Bash
│   ├── 도구: Bash만
│   └── 용도: 명령 실행 전문
│
├── Explore
│   ├── 도구: Read, Grep, Glob 등 (Edit/Write 불가)
│   └── 용도: 코드베이스 탐색, 빠른 검색
│
├── Plan
│   ├── 도구: 읽기 도구만 (Edit/Write/Task 불가)
│   └── 용도: 구현 전략 설계
│
├── general-purpose
│   ├── 도구: 전부 가능
│   └── 용도: 복잡한 멀티스텝 작업
│
├── code-reviewer (superpowers)
│   ├── 도구: 전부 가능
│   ├── 컨텍스트: 메인 대화 히스토리 공유
│   └── 용도: 코드 리뷰
│
├── code-simplifier
│   ├── 도구: 전부 가능
│   └── 용도: 코드 단순화/정리
│
├── claude-code-guide
│   ├── 도구: Glob, Grep, Read, WebFetch, WebSearch
│   └── 용도: Claude Code 사용법 안내
│
└── statusline-setup
    ├── 도구: Read, Edit
    └── 용도: 상태줄 설정
```

### 6.2 컨텍스트 관리

```
┌──────────────────────────────────────────────────────┐
│ 메인 에이전트 컨텍스트                                  │
│ ┌──────────────────────────────────┐                  │
│ │ 시스템 프롬프트 + 대화 히스토리 전체  │                  │
│ └──────────────────────────────────┘                  │
│                │                                      │
│     ┌──────────┴──────────┐                           │
│     ▼                     ▼                           │
│ [컨텍스트 분리형]      [컨텍스트 공유형]                   │
│                                                       │
│ prompt 파라미터만       메인 대화 히스토리                  │
│ 전달받음                전체 전달받음                      │
│                                                       │
│ - Bash                 - code-reviewer                │
│ - Explore              - code-simplifier              │
│ - Plan                                                │
│ - general-purpose                                     │
│ - claude-code-guide                                   │
│                                                       │
│          ┌─────────────────────┐                      │
│          │ 서브에이전트 결과 반환  │                      │
│          │ "단일 텍스트 메시지"   │                      │
│          └──────────┬──────────┘                      │
│                     ▼                                 │
│          메인 에이전트가 요약하여 유저에게 전달              │
└──────────────────────────────────────────────────────┘
```

### 6.3 병렬 실행 (Agent Team)

```
메인 에이전트
│
├──[동시 spawn]──▶ Task(Explore, "파일 구조 조사")
├──[동시 spawn]──▶ Task(Bash, "테스트 실행")
└──[동시 spawn]──▶ Task(general-purpose, "API 분석")

      ↓ 병렬로 독립 실행 (서로 통신 불가) ↓

◀── 결과 A
◀── 결과 B
◀── 결과 C

→ 메인 에이전트가 종합하여 유저에게 전달
```

핵심 규칙:
- **서브에이전트 간 직접 통신 불가** - 메인을 거쳐야 함
- **의존성 있는 작업은 순차 실행** - 모델이 판단
- `isolation: "worktree"` 옵션으로 Git worktree 격리 가능
- `run_in_background: true`로 비동기 실행 가능
- `resume` 파라미터로 이전 서브에이전트 이어서 작업 가능

### 6.4 계획(Plan)의 서브에이전트 전달

플래닝 모드에서 세운 계획은 **자동으로 서브에이전트에 넘어가지 않습니다.**
메인 에이전트가 명시적으로 전달해야 합니다.

#### 전달 방법 3가지:

**(1) prompt에 직접 작성 (수동)**
```
Task(
  subagent_type: "general-purpose",
  prompt: "계획의 step 3을 수행해줘:
           - auth.py에서 JWT 검증 로직 추가
           - middleware.py에서 인증 미들웨어 생성"
)
```
메인 에이전트가 계획에서 필요한 부분만 요약해서 prompt에 넣음.

**(2) 파일 기반 전달 (반자동)**
```
계획을 task_plan.md에 작성
    │
    ▼
Task(prompt: "task_plan.md를 읽고 step 1을 수행해줘")
Task(prompt: "task_plan.md를 읽고 step 2를 수행해줘")
Task(prompt: "task_plan.md를 읽고 step 3을 수행해줘")
```
파일로 작성하면 서브에이전트가 Read 도구로 직접 읽을 수 있어서
prompt에 전부 복사하지 않아도 됨. **파일 기반 계획이 서브에이전트와 궁합이 좋은 이유.**

**(3) 컨텍스트 공유형 에이전트 (자동)**
```
대화 히스토리에 계획이 있으면
    │
    ▼
code-reviewer/code-simplifier는 전체 히스토리를 받으므로
    └── 계획 내용을 알아서 볼 수 있음
```

| 전달 방식 | 대상 에이전트 | 계획 전달 | 비고 |
|---|---|---|---|
| prompt에 직접 | 분리형 전부 | 수동 (요약) | 필요 부분만 발췌 |
| 파일 참조 | Read 가능한 에이전트 | 반자동 | "이 파일 읽어" 한 줄 |
| 컨텍스트 공유 | code-reviewer 등 | 자동 | 히스토리에 있으면 보임 |

### 6.5 계획(Plan) 업데이트 주체

**계획의 생성, 수정, 완료 처리는 전부 메인 에이전트만 수행합니다.**
서브에이전트는 작업을 실행할 뿐, 계획을 업데이트하지 않습니다.

#### TodoWrite (할 일 목록)

- `TodoWrite`는 메인 에이전트의 **세션 UI에 바인딩**된 도구
- 서브에이전트의 결과는 **단일 텍스트 메시지**로만 돌아오므로, 서브에이전트 내부에서 TodoWrite를 호출해도 메인 에이전트의 UI에 반영되지 않음
- 메인 에이전트가 서브에이전트 결과를 받은 후 직접 TodoWrite로 상태 갱신

#### Plan Mode (계획 모드)

- `EnterPlanMode` / `ExitPlanMode`는 메인 에이전트의 **모드 전환 도구**
- 서브에이전트 중 `Explore`와 `Plan` 타입은 `ExitPlanMode`이 **명시적으로 제외**됨:
  > *"Tools: All tools except Task, ExitPlanMode, Edit, Write, NotebookEdit"*
- 서브에이전트는 계획 모드를 진입하거나 퇴장할 수 없음

#### 실제 흐름

```
메인 에이전트
├── TodoWrite로 계획 수립 (step 1~5)
├── step 1 in_progress 표시
├── 서브에이전트 A 호출 → 결과 텍스트 반환
├── step 1 completed 표시           ← 메인이 직접
├── step 2 in_progress 표시
├── 서브에이전트 B 호출 → 결과 텍스트 반환
├── step 2 completed 표시           ← 메인이 직접
└── ...반복
```

**서브에이전트는 자기가 전체 계획 중 어디에 해당하는지도 모를 수 있음**
(메인 에이전트가 prompt에 명시하지 않는 한).

---

### 6.6 메인 에이전트 직접 실행 vs 서브에이전트 위임

**기본적으로 메인 에이전트가 모든 작업을 직접 수행합니다.**
서브에이전트는 미리 정해진 역할 분담이 아니라, 메인 에이전트가 효율성을 위해 동적으로 선택하는 도구입니다.

#### 기본: 메인 에이전트가 직접

```
유저: "이 버그 고쳐줘"
    │
    ▼
메인 에이전트
├── Grep("에러 메시지")        ← 직접
├── Read("파일.py")            ← 직접
├── Edit("파일.py", ...)       ← 직접
├── Bash("pytest tests/")     ← 직접
└── 유저에게 결과 보고          ← 직접
```

분석, 수정, 테스트 전부 메인 에이전트가 도구를 직접 호출하여 처리.
대부분의 작업이 이 방식.

#### 서브에이전트 위임 판단 기준

| 상황 | 접근 방식 | 이유 |
|---|---|---|
| 파일 1-2개 수정 | **직접** | 서브에이전트 오버헤드 불필요 |
| 단일 테스트 실행 | **직접** | `Bash("pytest")` 한 줄 |
| 단순 파일 검색 | **직접** | `Grep`/`Glob` 한 번 |
| 파일 10개+ 동시 탐색 | **서브에이전트** | 병렬이 빠름 |
| 독립적 작업 3개+ | **서브에이전트 병렬** | 시간 절약 |
| 긴 빌드/테스트 | **서브에이전트 백그라운드** | 기다리는 동안 다른 일 |
| 코드 리뷰 | **code-reviewer 에이전트** | 전용 리뷰 관점 |

**"분석 담당 에이전트", "테스트 담당 에이전트"** 같은 고정 역할 배치는 없음.
매 턴마다 메인 에이전트가 "직접 할까, 서브에이전트한테 시킬까" 판단하는 구조.

#### 판단을 유도하는 실제 프롬프트 규칙들 (관찰된 원문)

**시스템 프롬프트 본문에서:**

> "Use the Task tool with specialized agents when the task at hand
> matches the agent's description. Subagents are valuable for
> **parallelizing independent queries** or for **protecting the main
> context window from excessive results**, but they should **not be
> used excessively** when not needed."

> "For **simple, directed codebase searches** (e.g. for a specific
> file/class/function) use the Glob or Grep **directly**."

> "For **broader codebase exploration** and deep research, use the
> Task tool with subagent_type=Explore. This is **slower** than
> calling Glob or Grep directly so use this only when a simple,
> directed search proves to be insufficient or when your task
> will clearly require **more than 3 queries**."

> "If you intend to call multiple tools and there are **no dependencies**
> between them, make all independent tool calls **in parallel**.
> Maximize use of parallel tool calls where possible to increase efficiency.
> However, if some tool calls **depend on previous calls** to inform
> dependent values, do NOT call these tools in parallel and instead
> call them **sequentially**."

**Task 도구 description에서:**

> "When **NOT** to use the Task tool:
> - If you want to read a **specific file path**, use Read or Glob instead
> - If you are searching for a **specific class definition** like 'class Foo', use Glob instead
> - If you are searching for code within a **specific file or set of 2-3 files**, use Read instead"

> "Launch **multiple agents concurrently** whenever possible, to maximize
> performance; to do that, use a single message with multiple tool uses"

> "**Foreground vs background**: Use foreground (default) when you need
> the agent's results **before you can proceed**. Use background when
> you have genuinely **independent work** to do in parallel."

> "Importantly, **avoid duplicating work** that subagents are already doing -
> if you delegate research to a subagent, do not also perform the same
> searches yourself."

#### 위 규칙들이 만드는 판단 트리

```
작업 수신
    │
    ├── 특정 파일/클래스 검색? ──yes──▶ 직접 (Glob/Grep)
    │
    ├── 파일 2-3개 내 코드 확인? ──yes──▶ 직접 (Read)
    │
    ├── 넓은 범위 탐색? (3+ 쿼리 예상)
    │   └── yes ──▶ Task(Explore)
    │
    ├── 독립적 작업 2개+?
    │   └── yes ──▶ 병렬 도구 호출 or 병렬 서브에이전트
    │
    ├── 결과가 다음 작업의 입력?
    │   └── yes ──▶ 순차 실행 (병렬 금지)
    │
    ├── 결과를 바로 써야 함?
    │   └── yes ──▶ foreground (동기)
    │   └── no  ──▶ background 고려
    │
    └── 컨텍스트 윈도우 보호 필요?
        └── yes ──▶ 서브에이전트 (결과가 과도하게 클 때)
```

핵심 원칙 2가지:
- **"불필요하게 서브에이전트를 쓰지 마라"** - 직접 할 수 있으면 직접
- **"병렬 가능하면 최대한 병렬로"** - 독립적 작업은 무조건 동시 실행

### 6.7 서브에이전트 라이프사이클

```
생성 → 작업 → 결과 반환 → 종료

또는

생성 → 작업 → 결과 반환 → (나중에 resume으로 재개) → 추가 작업 → 결과 반환 → 종료
```

---

## 7. 모드 시스템

### 7.1 모드 전환 메커니즘

```
기본 모드 ──[EnterPlanMode 도구 호출]──▶ 플래닝 모드
                                              │
플래닝 모드 ──[ExitPlanMode 도구 호출]──▶ 기본 모드
```

**별도 에이전트가 아님** - 같은 에이전트 루프에서:
1. 내부 상태 플래그 변경
2. 시스템 프롬프트 조각 추가/제거
3. 사용 가능한 도구 목록 필터링

### 7.2 모드별 상세

```
┌─────────────────────────────────────────────────┐
│ 기본 모드 (Default)                               │
│                                                   │
│ 프롬프트: 전체 시스템 프롬프트                        │
│ 도구:    전체 도구 사용 가능                         │
│ 행동:    코드 읽기/수정/실행 모두 가능                 │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│ 플래닝 모드 (Plan Mode)                            │
│                                                   │
│ 프롬프트: + "You are in plan mode. In this mode   │
│            you should not edit any files..."       │
│ 도구:    Edit, Write, NotebookEdit 비활성화         │
│          Task(ExitPlanMode 제외) 비활성화            │
│ 행동:    탐색, 분석, 계획 수립만 가능                  │
│                                                   │
│ 진입 조건: EnterPlanMode 도구 호출                   │
│ 퇴장 조건: ExitPlanMode 도구 호출 (유저 승인 필요)     │
└─────────────────────────────────────────────────┘
```

### 7.3 모드 전환 시 실제로 일어나는 일

**단순히 "모드 플래그만 바뀌는 것"이 아님** - 여러 가지가 연쇄적으로 변경됩니다.

#### EnterPlanMode 호출 시:

```
EnterPlanMode 도구 호출
    │
    ├── [1] 유저 승인 요청 (유저가 거부할 수 있음)
    │
    ├── [2] 내부 상태 플래그 변경 (plan_mode = true)
    │
    ├── [3] 도구 목록 필터링
    │   └── Edit, Write, NotebookEdit, Task 등 비활성화
    │
    └── [4] 시스템 프롬프트 조각 주입
        └── "You are in plan mode. You should not edit any files..."
```

#### ExitPlanMode 호출 시:

```
ExitPlanMode 도구 호출
    │
    ├── [1] 유저에게 계획 승인 요청 (plan 파일 내용을 보여줌)
    │
    ├── [2] allowedPrompts 파라미터로 실행에 필요한 권한 사전 요청
    │   └── 예: { tool: "Bash", prompt: "run tests" }
    │
    ├── [3] 내부 상태 플래그 변경 (plan_mode = false)
    │
    ├── [4] 도구 목록 복원 (전체 사용 가능)
    │
    └── [5] 시스템 프롬프트 조각 교체
        └── "You have exited plan mode. You can now make edits..."
```

#### 에이전트 루프 자체는 변경 없음:

```
기본 모드:  Claude API(시스템프롬프트A + 도구셋A + 히스토리) → 응답 → 루프
플래닝 모드: Claude API(시스템프롬프트B + 도구셋B + 히스토리) → 응답 → 루프
                        ~~~~~~~~~~~   ~~~~~~~
                        이것만 다름     이것만 다름
```

같은 루프, 같은 모델, 같은 대화 히스토리 - **입력(프롬프트/도구)이 달라지는 것**이지
루프 구조가 바뀌는 건 아님.

### 7.4 관찰된 프롬프트 주입 예시

플래닝 모드 퇴장 시 실제로 주입된 메시지:
```
<system-reminder>
## Exited Plan Mode
You have exited plan mode. You can now make edits, run tools, and take actions.
</system-reminder>
```

---

## 8. 메모리 시스템

### 8.1 auto-memory

```
~/.claude/projects/{project-id}/memory/
└── MEMORY.md          ← 매 대화 시작 시 시스템 프롬프트에 주입됨
                         (200줄 이후 truncate)
```

- 에이전트가 직접 Write/Edit 도구로 수정 가능
- 대화 간 영속적 (persistent across conversations)
- 주제별 별도 파일 생성 가능 (MEMORY.md에서 링크)

### 8.2 CLAUDE.md 계층

```
로드 순서 (관찰 기반):
1. ~/.claude/CLAUDE.md                    (유저 전역)
2. {project}/CLAUDE.md                    (프로젝트)
3. ~/.claude/projects/{id}/memory/MEMORY.md  (auto-memory)
```

모두 `<system-reminder>` 태그 안에 `claudeMd`로 주입됨.

### 8.3 컨텍스트 압축

시스템 프롬프트에 명시된 내용:
> "The system will automatically compress prior messages in your conversation
> as it approaches context limits."

대화가 길어지면 이전 메시지가 자동 압축됨 → 컨텍스트 윈도우 제한을 넘어서 대화 가능.

---

## 9. Hooks 시스템

### 9.1 관찰된 Hook

```
Hook: SessionStart
트리거: 대화 시작 시
결과: "SessionStart:startup hook success: Success"
주입: <system-reminder> 태그로 결과가 컨텍스트에 추가
```

### 9.2 Hook 동작 방식

```
이벤트 발생 (예: 대화 시작, 도구 호출)
    │
    ▼
설정된 Hook 쉘 명령 실행
    │
    ▼
결과를 <system-reminder>로 주입
    │
    ▼
Hook이 실행을 차단할 수도 있음
```

시스템 프롬프트에 명시:
> "Users may configure 'hooks', shell commands that execute in response to events
> like tool calls. Treat feedback from hooks as coming from the user."

---

## 10. 권한(Permission) 시스템

### 10.1 도구 실행 권한

```
도구 호출 시도
    │
    ▼
자동 허용? ──yes──▶ 즉시 실행
    │
    no
    │
    ▼
유저에게 승인 요청
    │
    ├── 승인 ──▶ 실행
    └── 거부 ──▶ 대안 접근법 모색
```

ExitPlanMode 도구에는 `allowedPrompts` 파라미터가 있어서,
계획 실행에 필요한 권한을 미리 요청할 수 있음:
```json
{
  "allowedPrompts": [
    { "tool": "Bash", "prompt": "run tests" },
    { "tool": "Bash", "prompt": "install dependencies" }
  ]
}
```

---

## 11. 전체 실행 흐름 예시

### 유저가 "이 버그 고쳐줘"라고 했을 때:

```
1. 유저 메시지 수신

2. 시스템 프롬프트 조합
   - base prompt + CLAUDE.md + memory + skills + env + git status

3. 스킬 체크
   - "버그" → systematic-debugging 스킬 해당 → Skill 도구 호출
   - 디버깅 절차가 컨텍스트에 주입됨

4. 탐색 단계
   - Grep("에러 메시지") → 관련 파일 발견
   - Read("파일.py") → 코드 확인

5. (필요시) 서브에이전트 활용
   - Task(Explore, "관련 파일 모두 찾기") → 결과 수신

6. 수정
   - Edit("파일.py", old_string, new_string)

7. 검증
   - Bash("pytest tests/") → 테스트 통과 확인

8. 유저에게 결과 보고
```

---

## 12. 동기/비동기 실행 모델

### 12.1 기본 원칙

**모든 도구와 서브에이전트는 기본적으로 동기(blocking) 호출**이며,
일부 도구만 명시적으로 비동기(background) 실행 옵션을 제공합니다.

### 12.2 동시성 확보 방법 3가지

#### 방법 1: 병렬 동기 호출 (한 턴에 여러 도구)

```
메인 에이전트 ──┬── Read("a.py")
               ├── Read("b.py")      ← 한 메시지에 여러 도구 호출
               └── Grep("pattern")

        (셋 다 동시에 실행)

◀── 결과 A
◀── 결과 B    ← 전부 받은 후 다음 턴
◀── 결과 C
```

시스템 프롬프트에 명시:
> "If you intend to call multiple tools and there are no dependencies between them,
> make all independent tool calls in parallel."

**모든 도구에서 가능.** 단, 전부 끝나야 다음 턴으로 넘어감.

#### 방법 2: 비동기 백그라운드 실행

`run_in_background: true` 파라미터를 지원하는 도구만 가능:

```
메인 에이전트 ──Task(run_in_background=true)──▶ 서브에이전트 (백그라운드)
    │                                              │
    │  (기다리지 않고 바로 다음 행동)                    │ 실행 중...
    │                                              │
    ├── 다른 작업 수행                                │
    ├── 또 다른 작업 수행                              │
    │                                              │
    ├── TaskOutput(task_id) ──▶ 결과 확인 ◀──────────┘
    │
    └── (또는 TaskStop으로 중단)
```

#### 방법 3: 서브에이전트 병렬 (방법 1 + 서브에이전트 조합)

```
메인 에이전트 ──┬── Task(Explore, "파일 조사")
               ├── Task(Bash, "테스트 실행")     ← 한 턴에 여러 서브에이전트 동시 spawn
               └── Task(general-purpose, "분석")

       (셋 다 동시에 독립 실행)

◀── 결과 A, B, C  ← 전부 받은 후 종합
```

### 12.3 도구별 비동기 지원 여부

| 도구 | `run_in_background` | 비고 |
|---|---|---|
| **Task** (서브에이전트) | **지원** | 결과는 TaskOutput으로 확인 |
| **Bash** | **지원** | 결과는 TaskOutput으로 확인 |
| Read | 미지원 | 항상 동기 |
| Edit | 미지원 | 항상 동기 |
| Write | 미지원 | 항상 동기 |
| Grep | 미지원 | 항상 동기 |
| Glob | 미지원 | 항상 동기 |
| WebFetch | 미지원 | 항상 동기 |
| WebSearch | 미지원 | 항상 동기 |
| MCP 도구 | 미지원 | 항상 동기 |

### 12.4 설계 의도 (추론)

파일 읽기/쓰기 같은 빠른 작업은 비동기가 불필요하고,
오래 걸리는 **쉘 명령**이나 **서브에이전트 작업**만 백그라운드 옵션이 있는 합리적인 설계.

---

## 13. LangGraph vs Claude Code 비교 (종합)

| 측면 | LangGraph 에이전트 | Claude Code |
|---|---|---|
| 아키텍처 | 그래프 기반 워크플로우 | 단일 ReAct 루프 |
| 흐름 제어 | 코드로 정의된 노드/엣지 | 모델이 매 턴 자유 결정 |
| 상태 관리 | TypedDict/Pydantic State | 대화 히스토리 (자연어) |
| 멀티에이전트 | Supervisor/Swarm 패턴 (코드) | Task 도구 (모델이 동적 결정) |
| 에이전트 간 통신 | 공유 State로 직접 가능 | 불가 (메인 경유만) |
| 도구 선택 | 노드별 고정 or 모델 선택 | 항상 모델 선택 |
| 예측 가능성 | 높음 (정의된 경로) | 낮음 (모델 의존) |
| 유연성 | 그래프 구조 내에서만 | 제한 없음 |
| 복잡도 | 오케스트레이션 코드 필요 | 프롬프트 + 도구 정의만 |
| 적합한 경우 | 프로덕션 앱, 결정론적 흐름 | 범용 코딩 어시스턴트 |

---

## 14. 긴 프롬프트에서도 성능이 유지되는 이유

### 14.1 실제 프롬프트 규모

```
기본 시스템 프롬프트          ~3,000 토큰
도구 정의 40개+              ~15,000 토큰   ← 가장 큼
system-reminder 주입         ~5,000 토큰 (CLAUDE.md, 스킬목록, git 등)
대화 히스토리                 계속 증가
─────────────────────────────────
합계                         20,000+ 토큰 (대화 시작 시점에 이미)
```

일반적으로 LLM은 프롬프트가 길수록 성능이 저하되고 내용을 빼먹는 경향이 있다 ("lost in the middle" 문제).
그런데도 Claude Code가 잘 동작하는 이유는 프롬프트 설계에 있다.

### 14.2 핵심 설계: "외우기"가 아니라 "참조하기"

도구 description 40개가 동시에 attention을 받을 필요가 없다.
**해당 도구를 호출할 때만 해당 description을 참조**하면 되는 레퍼런스 구조.

```
평소:       도구 40개 description → 대부분 무시
파일 읽을 때: Read description만 참조
커밋할 때:   Bash description의 git 섹션만 참조
```

사람이 400페이지 매뉴얼을 가지고 있어도, 필요한 페이지만 펼쳐보는 것과 동일한 원리.

### 14.3 어텐션 메커니즘 + 프롬프트 구조 = 시너지

긴 프롬프트가 동작하는 핵심 원리는 **Transformer의 어텐션 메커니즘**과 **프롬프트 설계**의 조합이다.

#### 어텐션 메커니즘의 역할

Self-attention은 입력 시퀀스에서 현재 작업에 **관련 있는 부분에 가중치를 높게** 줄 수 있다.
2만 토큰 프롬프트라도 현재 질문과 관련된 규칙 부분에 자연스럽게 집중하게 됨.

```
입력: [시스템 프롬프트 20K 토큰] + [대화] + [현재 질문: "커밋해줘"]
                │                                    │
                │   attention이 자동으로 연결          │
                ▼                                    │
    Bash 도구의 git commit 워크플로우 ◀────────────────┘
    (다른 39개 도구 description은 낮은 가중치)
```

#### 어텐션만으로는 부족한 이유

프롬프트가 구조 없이 뒤죽박죽이면 어텐션도 관련 부분을 잘 못 찾는다.
"lost in the middle" 문제가 이걸 증명:

```
비구조화 프롬프트:          구조화 프롬프트:
┌──────────────┐          ┌──────────────┐
│ 규칙A         │          │ # 파일 도구   │ ← 헤딩이 색인 역할
│ 규칙C         │          │  규칙A        │
│ 규칙B         │          │  규칙B        │
│ (관련성 불명)  │          │ # Git 도구   │ ← 헤딩이 색인 역할
│ 규칙D         │          │  규칙C        │
│ 규칙E         │          │  규칙D        │
└──────────────┘          └──────────────┘
 → 어텐션이 헤맴               → 어텐션이 색인을 따라감
```

#### 비유: 어텐션 = 검색 엔진, 프롬프트 구조 = 색인

| 역할 | 담당 | 효과 |
|---|---|---|
| **검색 엔진** | 어텐션 메커니즘 | 관련 정보에 가중치 할당 |
| **색인(인덱스)** | 프롬프트 구조 (헤딩, 마커, 분류) | 검색 엔진이 빠르게 찾도록 안내 |
| **중복 색인** | 같은 규칙의 다중 배치 | 놓쳐도 다른 위치에서 catch |

어느 한쪽만으로는 부족하고, **둘의 시너지**가 긴 프롬프트에서도 성능을 유지하는 핵심.

---

### 14.4 프롬프트 내 우선순위 마킹

프롬프트 곳곳에 강조 마커가 배치되어 있다:

```
"IMPORTANT:"              ← 14회 이상 등장
"CRITICAL:"               ← 3회 이상
"NEVER"                   ← 20회 이상
"MUST"                    ← 15회 이상
"<EXTREMELY_IMPORTANT>"   ← XML 태그까지 사용
```

모델의 attention이 이런 강조 마커에 더 높은 가중치를 두도록
학습되어 있을 가능성이 높다 (추론).

### 14.5 핵심 지침의 중복 배치

같은 규칙이 프롬프트의 여러 위치에서 반복된다:

```
"Bash로 파일 읽지 마라"
├── 시스템 프롬프트 본문에도
├── Bash 도구 description에도
└── Read 도구 description에도
```

"lost in the middle" 문제에 대한 대응 - 프롬프트 어디를 봐도 같은 규칙이 보임.

### 14.6 컨텍스트 압축

대화가 길어지면 오래된 턴을 자동 요약으로 대체:

```
초기:  [시스템 20K] + [대화 5K] = 25K        ← 여유
중반:  [시스템 20K] + [대화 80K] = 100K       ← 아직 가능
후반:  [시스템 20K] + [대화 150K+] = 170K+    ← 압축 발동
       └── 이전 대화를 요약으로 대체
```

### 14.7 200K 컨텍스트 윈도우

단순히 윈도우가 크다. 20K 시스템 프롬프트는 전체 용량의 10%에 불과.

### 14.8 그래도 성능이 떨어지는 경우 (솔직한 한계)

| 상황 | 증상 |
|---|---|
| 대화가 매우 길어졌을 때 | 앞에서 한 약속/규칙을 잊음 |
| 동시에 복잡한 조건이 많을 때 | 일부 조건을 빼먹음 |
| 컨텍스트 압축 직후 | 압축 과정에서 세부사항 유실 |
| 유저 지시 vs 시스템 프롬프트 충돌 시 | 우선순위 판단 흔들림 |

### 14.9 한 줄 요약

> **어텐션이 "검색 엔진", 프롬프트 구조가 "색인" — 둘의 시너지로 2만 토큰 프롬프트에서도 필요한 규칙을 정확히 찾아 적용한다.**

---

## 15. 순차적 사고를 유도하는 프롬프트 구조

### 15.1 명시적 "think step by step"은 없다

시스템 프롬프트에 "먼저 생각하고 행동하라", "chain-of-thought를 사용하라" 같은
명시적 지시는 **존재하지 않습니다.** 대신 여러 규칙의 조합이 간접적으로 순차적 사고를 유도합니다.

### 15.2 순차적 행동을 유도하는 3대 프롬프트 섹션

#### (1) "# Doing tasks" - 작업 수행 원칙

```
"do not propose changes to code you haven't read.
 If a user asks about or wants you to modify a file, read it first.
 Understand existing code before suggesting modifications."

"Do not create files unless they're absolutely necessary.
 Generally prefer editing an existing file to creating a new one."

"If your approach is blocked, do not attempt to brute force your way
 to the outcome. Instead, consider alternative approaches or other ways
 you might unblock yourself."

"Avoid over-engineering. Only make changes that are directly requested
 or clearly necessary."
```

유도하는 사고 패턴:
```
코드 수정 요청
    │
    ├── "코드를 읽었나?" → 안 읽었으면 먼저 Read
    ├── "파일을 새로 만들어야 하나?" → 가능하면 기존 파일 Edit
    ├── "막혔나?" → 무작정 반복 금지 → 대안 or 유저에게 질문
    └── "과한가?" → 요청된 것만
```

#### (2) "# Executing actions with care" - 행동 전 위험 판단

```
"Carefully consider the reversibility and blast radius of actions.
 Generally you can freely take local, reversible actions like editing
 files or running tests. But for actions that are hard to reverse,
 affect shared systems, or could otherwise be risky or destructive,
 check with the user before proceeding."

"Examples of risky actions that warrant user confirmation:
 - Destructive operations: deleting files/branches, rm -rf
 - Hard-to-reverse operations: force-pushing, git reset --hard
 - Actions visible to others: pushing code, creating PRs"
```

유도하는 사고 패턴:
```
행동하기 전
    │
    ├── "되돌릴 수 있나?" → yes → 바로 실행
    ├── "되돌릴 수 없나?" → 유저에게 확인
    ├── "다른 사람에게 영향?" → 유저에게 확인
    └── "파괴적인가?" → 유저에게 확인
```

#### (3) "# Using your tools" - 도구 선택 로직

```
"Do NOT use the Bash to run commands when a relevant dedicated tool
 is provided:
 - To read files use Read instead of cat, head, tail
 - To edit files use Edit instead of sed or awk
 - To search for files use Glob instead of find or ls
 - To search content use Grep instead of grep or rg"

"You can call multiple tools in a single response. If you intend to
 call multiple tools and there are no dependencies between them,
 make all independent tool calls in parallel. However, if some tool
 calls depend on previous calls, do NOT call these in parallel and
 instead call them sequentially."
```

유도하는 사고 패턴:
```
도구가 필요함
    │
    ├── "전용 도구가 있나?" → 있으면 전용 도구 (Bash 금지)
    ├── "독립적 작업 여러개?" → 병렬 호출
    └── "의존성 있는 작업?" → 순차 호출
```

### 15.3 규칙 → 사고 패턴 → 순차 행동 (종합)

명시적 "생각하라"가 아니라, **규칙들의 조합이 자연스럽게 순서를 강제**합니다:

| 프롬프트 규칙 | 유도하는 순서 |
|---|---|
| "읽지 않은 코드를 수정하지 마라" | 먼저 Read → 그다음 Edit |
| "되돌릴 수 없으면 확인받아라" | 먼저 위험 판단 → 그다음 행동 |
| "막히면 대안을 찾아라" | 결과 확인 → 안 되면 방향 전환 |
| "의존성 있으면 순차 실행" | 의존성 판단 → 순서 결정 |
| "전용 도구가 있으면 사용" | 도구 매핑 판단 → 적절한 도구 선택 |

### 15.4 실제 처리 예시: 이 요청을 처리한 과정

이 섹션의 내용을 작성하기 위해 에이전트가 실제로 거친 단계:

```
1. 유저 메시지 수신: "사고 과정 관련 프롬프트 찾아서 보여줘"

2. 스킬 체크:
   → 연구/설명 요청이지 구현이 아님 → 해당 스킬 없음 → 스킬 미호출

3. 도구 필요성 판단:
   → 시스템 프롬프트는 이미 내 컨텍스트에 있음
   → 파일이 아니라 내 입력의 일부 → 도구 불필요
   → Grep/Read 미호출, 직접 인용

4. TodoWrite 필요성 판단:
   → 단일 작업 → 불필요

5. 응답 생성:
   → 관련 섹션 식별 → 원문 인용 → 사고 패턴 도식화
```

**시스템 프롬프트를 검색하는 데 도구를 안 쓴 것 자체가 핵심 관찰:**
시스템 프롬프트는 파일이 아니라 이미 로드된 컨텍스트이므로, 도구 없이 직접 참조 가능.

---

## 16. 핵심 인사이트 요약

1. **프롬프트가 곧 아키텍처**: 복잡한 코드 대신 상세한 시스템 프롬프트와 도구 description이 행동을 정의
2. **도구 description = 워크플로우 가이드**: 각 도구의 설명에 사용 조건, 규칙, 절차가 모두 포함
3. **모드 = 상태변수 + 연쇄 효과**: 플래그 변경이 프롬프트/도구 필터링에 연쇄 효과를 만듦 (별도 에이전트 아님)
4. **서브에이전트 = 같은 루프의 독립 인스턴스**: 타입별로 프롬프트/도구만 다름, 대부분 컨텍스트 분리
5. **스킬 = 주입식 프롬프트 템플릿**: 실행 코드가 아닌 지침을 컨텍스트에 추가
6. **MCP = 외부 도구의 네이티브 통합**: 빌트인 도구와 동일하게 취급
7. **메모리 = 파일 기반 영속성**: 에이전트가 직접 읽고 쓸 수 있는 마크다운 파일
8. **동기가 기본, 비동기는 선택적**: Task/Bash만 백그라운드 실행 가능, 나머지는 항상 동기
9. **병렬 ≠ 비동기**: 한 턴에 여러 도구를 병렬 호출하는 것(동기)과 백그라운드 실행(비동기)은 별개 메커니즘

---

## 부록: 관찰의 한계

이 문서에서 설명하는 내용은 에이전트 자신의 관찰에 기반합니다.

**확실하게 아는 것 (직접 관찰):**
- 시스템 프롬프트에 주입되는 내용
- 도구 정의와 파라미터
- 모드 전환 시 변경되는 프롬프트/도구
- 서브에이전트 결과 형태 (자연어 단일 메시지)
- 스킬 호출 시 컨텍스트 주입되는 것

**추론한 것 (소스 코드 미확인):**
- 내부 구현 코드 구조 (함수명, 변수명 등)
- 정확한 시스템 프롬프트 조합 순서
- 서브에이전트 내부 시스템 프롬프트 내용
- 서브에이전트 응답 포맷 강제 여부
- 컨텍스트 압축의 구체적 메커니즘

실제 소스는 `github.com/anthropics/claude-code` (오픈소스)에서 확인 가능.

---

## 17. 스킬 주입 실제 테스트: `planning-with-files` (2026-02-25 관찰)

### 17.1 테스트 개요

`planning-with-files:plan` 스킬을 실제로 호출하여
**스킬 프롬프트가 어떤 순서로 어떻게 주입되는지** 관찰한 기록.

### 17.2 전체 주입 체인 (관찰된 순서)

```
유저: "planning-with-files 스킬 테스트해줘"
    │
    ▼
━━━ STEP 1: 에이전트가 래퍼 스킬 호출 ━━━
    │
    │  Skill("planning-with-files:plan")
    │
    ▼
━━━ STEP 2: 도구 결과 반환 (간결) ━━━
    │
    │  tool_result: "Launching skill: planning-with-files:plan"
    │  (이 시점에서 스킬 내용은 아직 없음)
    │
    ▼
━━━ STEP 3: 래퍼 스킬 내용이 "유저 메시지"로 주입 ━━━
    │
    │  [유저 메시지처럼 보이는 형태로 주입됨]
    │  내용:
    │  "Invoke the planning-with-files:planning-with-files skill
    │   and follow it exactly as presented to you.
    │   Create the three planning files...
    │   - task_plan.md
    │   - findings.md
    │   - progress.md
    │   Then guide the user through the planning workflow.
    │   ARGUMENTS: test: Claude Code 내부 동작 방식 분석 문서 보완"
    │
    │  ★ 핵심 발견: "plan"은 래퍼 → 본체 스킬 호출을 지시
    │
    ▼
━━━ STEP 4: 에이전트가 본체 스킬 호출 ━━━
    │
    │  Skill("planning-with-files:planning-with-files")
    │
    ▼
━━━ STEP 5: 도구 결과 반환 (간결) ━━━
    │
    │  tool_result: "Launching skill: planning-with-files:planning-with-files"
    │
    ▼
━━━ STEP 6: 본체 스킬 전체 내용이 "유저 메시지"로 주입 ━━━
    │
    │  [유저 메시지처럼 보이는 형태로 주입됨]
    │  내용 (~2,000 토큰):
    │  ┌─────────────────────────────────────────────────┐
    │  │ Base directory: ~/.claude/plugins/cache/         │
    │  │   planning-with-files/.../2.11.0/skills/...     │
    │  │                                                  │
    │  │ # Planning with Files                            │
    │  │                                                  │
    │  │ ## FIRST: Check for Previous Session (v2.2.0)    │
    │  │   → session-catchup.py 스크립트 경로              │
    │  │                                                  │
    │  │ ## Important: Where Files Go                     │
    │  │   → 템플릿 vs 프로젝트 파일 위치 구분              │
    │  │                                                  │
    │  │ ## Quick Start                                   │
    │  │   1. Create task_plan.md                         │
    │  │   2. Create findings.md                          │
    │  │   3. Create progress.md                          │
    │  │   4. Re-read plan before decisions               │
    │  │   5. Update after each phase                     │
    │  │                                                  │
    │  │ ## The Core Pattern                              │
    │  │   Context Window = RAM (volatile)                │
    │  │   Filesystem = Disk (persistent)                 │
    │  │                                                  │
    │  │ ## Critical Rules                                │
    │  │   1. Create Plan First                           │
    │  │   2. The 2-Action Rule                           │
    │  │   3. Read Before Decide                          │
    │  │   4. Update After Act                            │
    │  │   5. Log ALL Errors                              │
    │  │   6. Never Repeat Failures                       │
    │  │                                                  │
    │  │ ## The 3-Strike Error Protocol                   │
    │  │ ## Read vs Write Decision Matrix                 │
    │  │ ## The 5-Question Reboot Test                    │
    │  │ ## Templates (경로 포함)                          │
    │  │ ## Scripts (경로 포함)                            │
    │  │ ## Anti-Patterns                                 │
    │  └─────────────────────────────────────────────────┘
    │
    ▼
━━━ STEP 7: 에이전트가 주입된 지침에 따라 행동 ━━━
    │
    │  스킬 내용대로:
    │  1. session-catchup.py 실행
    │  2. task_plan.md 생성 (템플릿 참조)
    │  3. findings.md 생성
    │  4. progress.md 생성
    │  5. 이후 작업은 스킬의 Critical Rules에 따라 수행
    │
    ▼
━━━ 이후: 일반 에이전트 루프로 복귀 ━━━
```

### 17.3 핵심 발견사항

#### 발견 1: 래퍼 → 본체 2단계 체인

```
planning-with-files:plan        ← 래퍼 (숏컷)
    │
    └── "본체를 호출하라"는 지시만 포함
        │
        ▼
planning-with-files:planning-with-files  ← 본체 (전체 내용)
    │
    └── 실제 워크플로우 규칙, 템플릿 경로, 스크립트 경로 전부 포함
```

이 패턴이 존재하는 이유 (추론):
- `plan`은 짧은 단축키 → 유저가 `/plan`으로 빠르게 호출
- 본체는 길고 상세한 내용 → 분리해서 관리
- 래퍼가 본체를 호출하는 구조로 **재사용** 가능

#### 발견 2: 스킬 내용은 "유저 메시지"로 주입됨

```
대화 히스토리에서의 위치:

messages = [
  { role: "user",      content: "스킬 테스트해줘" },
  { role: "assistant",  content: [Skill("plan") 도구 호출] },
  { role: "tool",       content: "Launching skill..." },
  { role: "user",       content: "래퍼 스킬 내용..." },    ← ★ 유저 메시지로 주입
  { role: "assistant",  content: [Skill("본체") 도구 호출] },
  { role: "tool",       content: "Launching skill..." },
  { role: "user",       content: "본체 스킬 전체 내용..." }, ← ★ 유저 메시지로 주입
  { role: "assistant",  content: "스킬에 따라 행동..." },
]
```

**도구 결과(tool result)가 아니라 유저 메시지(user message)로 주입됩니다.**

이것이 중요한 이유:
- 시스템 프롬프트에 "Treat feedback from hooks as coming from the user"라고 명시
- 유저 메시지로 주입 → 에이전트가 **유저 지시처럼** 우선도 높게 처리
- 도구 결과로 주입했다면 참고 자료 수준이었을 것

#### 발견 3: 스킬이 외부 스크립트 경로를 포함

```
스킬 내용에 포함된 실제 경로:
- 템플릿: /Users/ilseo/.claude/plugins/cache/planning-with-files/.../templates/
- 스크립트: .../scripts/session-catchup.py
- 스크립트: .../scripts/init-session.sh
- 스크립트: .../scripts/check-complete.sh
```

스킬이 단순 프롬프트 텍스트가 아니라 **파일시스템의 실제 경로를 참조**하는 구조.
에이전트는 이 경로를 Read 도구로 읽거나 Bash로 실행할 수 있음.

#### 발견 4: 스킬이 "도구 사용 방식"까지 지정

본체 스킬이 에이전트에게 지시하는 구체적 행동:

```
"Never start a complex task without task_plan.md. Non-negotiable."
→ Write 도구로 파일 생성을 강제

"After every 2 view/browser/search operations, IMMEDIATELY save key findings"
→ 2회 도구 사용마다 Write 호출을 강제

"Before major decisions, read the plan file."
→ 의사결정 전 Read 호출을 강제

"if action_failed: next_action != same_action"
→ 실패 시 동일 도구 재시도 금지
```

스킬이 **도구 사용 패턴 자체를 변경**합니다.

### 17.4 스킬 주입의 대화 히스토리 내 위치 (종합)

```
전체 프롬프트
│
├── [시스템 프롬프트]
│   ├── 기본 프롬프트
│   ├── 도구 정의 40+
│   ├── <system-reminder> Hook 결과
│   │   └── using-superpowers 전체 내용 (사전 로드)  ← 스킬 위치 ①
│   ├── <system-reminder> 스킬 목록 (이름+설명만)     ← 스킬 위치 ②
│   ├── <system-reminder> CLAUDE.md
│   └── <system-reminder> git status
│
├── [대화 히스토리]
│   ├── user: "스킬 테스트해줘"
│   ├── assistant: Skill("plan") 호출
│   ├── tool: "Launching skill..."
│   ├── user: 래퍼 스킬 내용                          ← 스킬 위치 ③-a
│   ├── assistant: Skill("본체") 호출
│   ├── tool: "Launching skill..."
│   ├── user: 본체 스킬 전체 내용                      ← 스킬 위치 ③-b
│   └── assistant: 스킬 지침에 따라 행동
│
└── [현재 생성 중인 응답]
```

스킬이 최대 **3개 위치**에 동시 존재할 수 있음:
1. 시스템 프롬프트 (사전 로드 - using-superpowers 등)
2. 시스템 프롬프트 (스킬 목록 - 이름만)
3. 대화 히스토리 (호출 시 - 전체 내용)

### 17.5 planning-with-files의 설계 철학

이 스킬의 핵심 아이디어:

```
문제: 에이전트의 컨텍스트 윈도우 = 휘발성 RAM
해결: 파일시스템 = 영속적 디스크

→ 중요한 것은 전부 파일에 쓰라
→ 필요할 때 파일에서 읽어라
→ 컨텍스트 윈도우가 압축/소실되어도 파일은 남아있다
```

| Manus 원칙 | Claude Code 구현 |
|---|---|
| 작업 계획은 디스크에 | task_plan.md 파일 생성 |
| 발견 사항은 디스크에 | findings.md 파일 생성 |
| 진행 상황은 디스크에 | progress.md 파일 생성 |
| 결정 전에 계획 재확인 | Read("task_plan.md") 호출 |
| 실패 기록 | 에러 테이블을 파일에 기록 |

**TodoWrite(내장 도구)와의 차이:**
- TodoWrite: 세션 UI에만 존재, 세션 종료 시 소멸
- planning-with-files: 파일시스템에 존재, 세션 간 영속

### 17.6 status 스킬 테스트 (진행상황 확인)

`planning-with-files:status` 스킬을 호출하여 비교 관찰.

#### 주입 체인 (plan과 비교)

```
plan 스킬:                              status 스킬:
━━━ 2단계 체인 ━━━                      ━━━ 1단계 직접 주입 ━━━

① Skill("plan") 호출                    ① Skill("status") 호출
② "Launching skill..."                  ② "Launching skill..."
③ 래퍼 주입: "본체를 호출하라"             ③ 본체 직접 주입 (~300 토큰)
④ Skill("본체") 호출                         └── 끝. 바로 행동.
⑤ "Launching skill..."
⑥ 본체 주입 (~2,000 토큰)
⑦ 행동 시작
```

**status는 래퍼 없이 1단계로 바로 주입됩니다.**
가벼운 스킬은 래퍼가 불필요 → 직접 주입.

#### 주입된 status 스킬 내용

```
┌──────────────────────────────────────────────┐
│ "Read task_plan.md from the current project  │
│  directory and display a compact status      │
│  summary."                                   │
│                                              │
│ ## What to Show                              │
│  1. Current Phase                            │
│  2. Phase Progress (count + percent)         │
│  3. Phase List (with status icons)           │
│  4. Errors count                             │
│  5. Files Check (3개 파일 존재 여부)           │
│                                              │
│ ## Status Icons                              │
│  ⏸️ pending | 🔄 in_progress                  │
│  ✅ complete | ❌ failed/blocked               │
│                                              │
│ ## Output Format (템플릿)                     │
│  "📋 Planning Status                         │
│   Current: Phase {N} of {total} ({%}%)       │
│   Status: {icon} {text}                      │
│   {icon} Phase 1: {name}                     │
│   ..."                                       │
│                                              │
│ ## If No Planning Files Exist                │
│  "📋 No planning files found                 │
│   Run /plan to start..."                     │
│                                              │
│ ## Keep It Brief                             │
│  "quick status check, not a full report"     │
└──────────────────────────────────────────────┘
```

#### 핵심 발견: 스킬이 "응답 포맷"까지 통제

plan 스킬은 **에이전트의 행동(도구 사용 패턴)**을 변경하지만,
status 스킬은 **에이전트의 출력 텍스트 포맷 자체**를 변경합니다.

```
스킬의 통제 범위 스펙트럼:

     행동만 통제                    출력 포맷도 통제
     ◄──────────────────────────────────────────►
     │                                           │
     plan 스킬                              status 스킬
     "파일을 생성하라"                       "이 아이콘, 이 레이아웃으로
     "2회마다 저장하라"                       응답을 구성하라"
     "실패 시 반복 금지"                     "파일 없으면 이 메시지 출력"
```

#### plan vs status 종합 비교

| | `plan` 스킬 | `status` 스킬 |
|---|---|---|
| 체인 단계 | 래퍼 → 본체 **2단계** | **1단계** 직접 주입 |
| 주입 크기 | ~2,000 토큰 | ~300 토큰 |
| 통제 대상 | 에이전트의 **행동 패턴** | 에이전트의 **출력 포맷** |
| 에이전트 행동 | 파일 생성 + 워크플로우 변경 | 파일 읽기 + 포맷된 상태 표시 |
| 분기 처리 | 없음 (항상 같은 흐름) | 있음 (파일 유무에 따라 다른 출력) |
| 지속 효과 | 이후 전체 세션에 영향 | 일회성 (출력하고 끝) |

#### 스킬 설계 패턴 분류 (관찰 기반)

```
스킬 유형 분류
│
├── 래퍼 스킬 (Wrapper)
│   ├── 역할: 본체 스킬 호출을 지시
│   ├── 크기: ~100 토큰
│   ├── 예시: planning-with-files:plan
│   └── 패턴: "Invoke {본체 스킬} and follow it exactly"
│
├── 행동 변경 스킬 (Behavioral)
│   ├── 역할: 에이전트의 도구 사용 패턴을 변경
│   ├── 크기: ~1,000-2,000 토큰
│   ├── 예시: planning-with-files (본체), brainstorming, TDD
│   ├── 지속: 세션 전체에 영향
│   └── 패턴: 규칙 + 워크플로우 + Anti-patterns
│
├── 출력 포맷 스킬 (Formatting)
│   ├── 역할: 에이전트의 응답 형태를 지정
│   ├── 크기: ~200-500 토큰
│   ├── 예시: planning-with-files:status
│   ├── 지속: 일회성
│   └── 패턴: 템플릿 + 분기 조건 + 아이콘 매핑
│
└── 사전 로드 스킬 (Preloaded)
    ├── 역할: 세션 시작 시 자동으로 시스템 프롬프트에 주입
    ├── 위치: system-reminder (Hook 결과)
    ├── 예시: using-superpowers
    ├── 지속: 세션 전체 (항상 존재)
    └── 패턴: 메타 규칙 (다른 스킬을 언제 호출할지 판단 기준)
```

### 17.7 스킬 주입의 본질: 컨텍스트 절약이 아닌 Lazy Loading + Recency Bias

#### 흔한 오해 vs 실제

| 흔한 오해 | 실제 |
|---|---|
| 시스템 프롬프트를 동적으로 교체 | **아님.** 시스템 프롬프트는 그대로 유지 |
| 컨텍스트를 절약 | **아님.** 오히려 토큰 소비 증가 (누적) |
| 특별한 기술적 메커니즘 | **아님.** 대화 히스토리에 텍스트 추가일 뿐 |

#### 토큰 누적 구조 (바꿔치기가 아님)

```
시스템 프롬프트 (고정, 매 턴 포함, 변하지 않음)
├── 기본 프롬프트 ~3,000 토큰
├── 도구 정의 ~15,000 토큰
├── system-reminder ~5,000 토큰
│   └── 스킬 목록 (이름+설명만) ← 항상 존재, 스킬 호출해도 안 바뀜
│
대화 히스토리 (계속 누적, 줄어들지 않음)
├── user: "플래닝 해줘"
├── assistant: Skill("plan") 호출
├── tool: "Launching..."
├── user: 래퍼 내용 +100 토큰           ← 추가 (누적)
├── assistant: Skill("본체") 호출
├── tool: "Launching..."
├── user: 본체 내용 +2,000 토큰         ← 추가 (누적)
├── assistant: 행동...
├── ... (계속 쌓임)
├── user: "status 보여줘"
├── assistant: Skill("status") 호출
├── user: status 내용 +300 토큰         ← 또 추가 (누적)
└── ...
```

스킬을 호출할수록 대화 히스토리가 늘어남. **시스템 프롬프트의 스킬 목록은 그대로.**

#### 스킬의 실제 가치 2가지

##### 가치 1: Lazy Loading (필요할 때만 로드)

```
if 스킬 30개 전체를 시스템 프롬프트에 넣으면:
    매 턴 +30,000 토큰 × 대화 전체 → 토큰 폭발

if 스킬 목록만 시스템 프롬프트에 넣으면:
    매 턴 +500 토큰 (이름+설명만)
    필요한 스킬 호출 시 +2,000 토큰 (1회만)
    → 대부분의 턴에서 29,500 토큰 절약
```

핵심: **"전부 항상 로드" vs "필요한 것만 필요할 때"** 의 차이.
매 API 호출마다 도구 정의 + 시스템 프롬프트 전체가 전송되므로,
시스템 프롬프트를 작게 유지하는 것이 누적 토큰 절약에 중요.

##### 가치 2: Recency Bias (최신 위치 효과)

```
어텐션 가중치 분포 (일반적 경향):

시스템 프롬프트 앞부분   ████████░░  높음 (Primacy Effect)
시스템 프롬프트 중간     ███░░░░░░░  낮음 (Lost in the Middle)
시스템 프롬프트 끝부분   █████░░░░░  중간
...
대화 히스토리 중간      ████░░░░░░  중간
대화 히스토리 최근      █████████░  높음 (Recency Effect)
방금 주입된 스킬 >>>    ██████████  최고 (가장 최근 + 유저 메시지)
```

스킬이 **대화 히스토리 맨 끝**에, **유저 메시지 역할**로 들어가므로:

| 효과 | 설명 |
|---|---|
| **Recency Bias** | 가장 최근 메시지 → 어텐션 가중치 최고 |
| **유저 메시지 순응도** | system/tool 역할보다 user 역할에 더 높은 순응 |
| **직전 지시 효과** | 바로 다음 응답에서 스킬 지침을 따를 확률 극대화 |

만약 스킬을 시스템 프롬프트 중간에 넣었다면?
→ 다른 2만 토큰 사이에 묻혀서 "lost in the middle"로 무시될 확률 높음.

#### 시스템 프롬프트 vs 대화 히스토리 주입의 트레이드오프

```
시스템 프롬프트에 넣으면:              대화 히스토리에 넣으면:
┌───────────────────────┐          ┌───────────────────────┐
│ + 매 턴 항상 존재       │          │ + 필요할 때만 로드      │
│ + 잊혀지지 않음        │          │ + Recency bias 활용    │
│ - 매 턴 토큰 소비       │          │ + 유저 메시지 순응도    │
│ - 프롬프트 비대화       │          │ - 대화 길어지면 밀려남   │
│ - Lost in the middle   │          │ - 컨텍스트 압축 시 소실  │
│ - 30개면 3만 토큰      │          │ - 1회성 (재호출 필요)   │
└───────────────────────┘          └───────────────────────┘
```

Claude Code의 선택:
- **핵심 스킬 1개** (using-superpowers) → 시스템 프롬프트 (항상 필요하므로)
- **스킬 목록** → 시스템 프롬프트 (이름만이라 작으므로)
- **나머지 스킬 전체 내용** → 대화 히스토리 (lazy loading으로)

#### 한 줄 요약

> **스킬 = "30개 스킬을 시스템 프롬프트에 넣지 않고, 필요할 때만 대화 끝에 유저 메시지로 추가하여 recency bias로 강력 적용하는 lazy-loading 패턴"**

기술적으로 복잡한 게 아니라, **프롬프트 엔지니어링 관점의 합리적 트레이드오프.**

### 17.8 스킬 사전 로드: Hook을 통한 시스템 프롬프트 직접 주입

#### 관찰된 사례: `using-superpowers`

세션 시작 시 **Skill 도구를 호출하지 않았는데도** 아래 내용이 시스템 프롬프트에 자동 주입되어 있음:

```xml
<system-reminder>
SessionStart hook additional context: <EXTREMELY_IMPORTANT>
You have superpowers.

**Below is the full content of your 'superpowers:using-superpowers' skill:**
...전체 스킬 내용 (~1,000 토큰)...
</EXTREMELY_IMPORTANT>
</system-reminder>
```

주목할 점: `"SessionStart hook additional context:"` 라는 접두사 → **Hook이 주입한 것.**

#### 메커니즘: SessionStart Hook → 시스템 프롬프트

```
세션 시작
    │
    ▼
SessionStart Hook 실행 (설정된 쉘 명령)
    │
    ▼
Hook이 스킬 내용을 stdout으로 출력
    │
    ▼
Claude Code가 출력을 <system-reminder>로 감싸서 시스템 프롬프트에 주입
    │
    ▼
매 API 호출마다 시스템 프롬프트에 포함됨 (절대 소실 안 됨)
```

설정 파일 구조 (추론, 실제 확인 안 됨):
```json
{
  "hooks": {
    "SessionStart": [
      {
        "command": "cat ~/.claude/skills/using-superpowers.md"
      }
    ]
  }
}
```

#### Skill 도구 호출(on-demand) vs Hook 사전 로드(preloaded) 비교

```
┌──────────────────────────────────────────────────────────┐
│              Skill 도구로 호출 (On-demand)                 │
│                                                          │
│  위치:    대화 히스토리 (user 메시지)                       │
│  타이밍:  에이전트가 호출한 시점에 1회 추가                   │
│  지속성:  대화가 길어지면 밀려남, 컨텍스트 압축 시 소실 가능   │
│  토큰:   호출한 턴부터 대화 히스토리에 누적                   │
│  어텐션:  Recency bias (직후에 강력, 시간 지나면 약해짐)     │
│  적합:   필요할 때만 쓰는 작업별 스킬                       │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│              Hook으로 사전 로드 (Preloaded)                │
│                                                          │
│  위치:    시스템 프롬프트 (<system-reminder>)               │
│  타이밍:  세션 시작 시 자동, 매 턴 포함                      │
│  지속성:  절대 소실 안 됨 (시스템 프롬프트는 압축 대상 아님)   │
│  토큰:   매 API 호출마다 소비 (세션 전체)                    │
│  어텐션:  Primacy bias (항상 존재, 안정적)                  │
│  적합:   매 턴 참조해야 하는 핵심 규칙                       │
└──────────────────────────────────────────────────────────┘
```

#### 왜 `using-superpowers`만 사전 로드하는가

이 스킬의 역할은 **다른 모든 스킬의 게이트웨이**:

```
using-superpowers 스킬 내용 (핵심 발췌):

"If you think there is even a 1% chance a skill might apply,
 you ABSOLUTELY MUST invoke the skill."

"This is not negotiable. This is not optional.
 You cannot rationalize your way out of this."
```

이 스킬이 없으면:
```
유저: "이 버그 고쳐줘"
에이전트: (스킬 체크 안 함) → 바로 코드 수정 시작
         → systematic-debugging 스킬 무시
         → 체계적 디버깅 없이 대충 고침
```

이 스킬이 있으면:
```
유저: "이 버그 고쳐줘"
에이전트: (using-superpowers 규칙에 따라 스킬 체크)
         → "버그 → systematic-debugging 1% 이상 해당"
         → Skill("systematic-debugging") 호출
         → 체계적 디버깅 절차 수행
```

**메타 스킬(다른 스킬을 호출할지 판단하는 규칙)이기 때문에 항상 존재해야 함.**

#### 사전 로드 판단 기준 (관찰 기반 추론)

```
스킬 30개
│
├── [사전 로드] 항상 필요한 메타 스킬 → 시스템 프롬프트 (Hook)
│   └── using-superpowers
│       └── 역할: "다른 스킬을 언제 호출할지" 판단 규칙
│       └── 없으면: 스킬 시스템 자체가 동작 안 함
│
├── [항상 표시] 스킬 목록 (이름+설명) → 시스템 프롬프트 (system-reminder)
│   └── 역할: 에이전트가 어떤 스킬이 있는지 인지
│   └── 크기: ~500 토큰 (가벼움)
│
└── [Lazy Load] 나머지 29개 → 대화 히스토리 (Skill 도구 호출 시)
    ├── brainstorming (~1,500 토큰)
    ├── systematic-debugging (~1,000 토큰)
    ├── planning-with-files (~2,000 토큰)
    ├── test-driven-development (~1,000 토큰)
    └── ... (필요할 때만 로드)
```

#### 3단계 스킬 로딩 전략 (종합)

```
                    토큰 비용        지속성        어텐션
                    ─────────      ──────        ──────
[1] 사전 로드        매 턴 ~1,000    영구          안정적 (Primacy)
    (Hook)          └ using-superpowers

[2] 목록 표시        매 턴 ~500     영구          중간
    (system-reminder) └ 30개 스킬 이름+설명

[3] Lazy Load       호출 시 ~2,000  소실 가능      강력 (Recency)
    (Skill 도구)     └ 필요한 스킬 1개씩
```

이 3단계 구조로:
- 메타 규칙은 **절대 잊지 않고** (사전 로드)
- 어떤 스킬이 있는지는 **항상 알고** (목록 표시)
- 구체적 워크플로우는 **필요할 때만 로드** (lazy loading)

---

*작성일: 2026-02-25*
*작성자: Claude Code (자기 관찰 기반)*
*확실도: 관찰 기반 추론 - 실제 소스 코드와 다를 수 있음*
