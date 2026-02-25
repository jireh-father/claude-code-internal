# Claude Code 전체 프롬프트 원문

> Claude Code CLI 에이전트가 자신의 컨텍스트에서 관찰한 전체 프롬프트를 대항목별로 분류한 것입니다.
> 작성일: 2026-02-25

## 파일 구성

| 파일 | 내용 | 구분자 방식 | 규모(추정) |
|---|---|---|---|
| `01_base_system_prompt.md` | 기본 시스템 프롬프트 본문 | 마크다운 `#` 헤더 | ~3,000 토큰 |
| `02_tool_definitions.md` | 도구 정의 40개+ (Bash, Read, Edit, Task 등) | `<functions>` XML + JSON | ~10,000-15,000 토큰 |
| `03_environment.md` | 환경 정보 (OS, 쉘, 모델, 작업 디렉토리) | 평문 | ~200 토큰 |
| `04_system_reminders_hooks.md` | Hook 실행 결과 (SessionStart) | `<system-reminder>` XML | ~50 토큰 |
| `05_skill_preloaded_using_superpowers.md` | 사전 로드 스킬 전체 내용 | `<EXTREMELY_IMPORTANT>` 중첩 XML | ~1,500 토큰 |
| `06_skills_list.md` | 사용 가능한 스킬 목록 (이름 + 설명) | 마크다운 불릿 리스트 | ~1,000 토큰 |
| `07_claude_md.md` | CLAUDE.md 3개 파일 (글로벌, 프로젝트, 메모리) | 텍스트 레이블 | ~2,000 토큰 |
| `08_git_status.md` | Git 상태 스냅샷 (브랜치, 변경, 커밋) | `gitStatus:` 레이블 | ~300 토큰 |
| `09_other_injections.md` | 기타 동적 주입 (리마인더, 압축 요약, 수정 알림 등) | `<system-reminder>` XML | 가변 |

## 전체 프롬프트 로드 순서

```
API 호출 시:
{
  "system": [01] + [03] ,
  "tools":  [02],
  "messages": [
    { "role": "system-reminder", "content": [04] + [05] + [06] + [07] + [08] },
    { "role": "user/assistant", "content": ... 대화 히스토리 ... },
    { "role": "system-reminder", "content": [09] 동적 주입들 }
  ]
}
```

## 주의사항

- 이 내용은 에이전트가 자신의 컨텍스트에서 직접 관찰한 것입니다
- 실제 소스 코드의 구조와 다를 수 있습니다
- `<system-reminder>` 내부의 정확한 순서는 추론입니다
- 실제 소스: `github.com/anthropics/claude-code` (오픈소스)
