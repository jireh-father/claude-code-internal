# 기타 주입 (Other Injections)

> 위 대항목에 속하지 않는 기타 주입 내용들.

---

## JSON 파라미터 가이드

시스템 프롬프트 끝부분에 주입되는 도구 사용 가이드:

```
When making function calls using tools that accept array or object parameters ensure those are structured using JSON. For example:

(XML 형태의 function_calls 예시가 포함됨 — 배열/객체 파라미터를 JSON으로 구조화하라는 지시)
```

## 병렬 도구 호출 가이드

```
Answer the user's request using the relevant tool(s), if they are available. Check that all the required parameters for each tool call are provided or can reasonably be inferred from context. IF there are no relevant tools or there are missing values for required parameters, ask the user to supply these values; otherwise proceed with the tool calls. If the user provides a specific value for a parameter (for example provided in quotes), make sure to use that value EXACTLY. DO NOT make up values for or ask about optional parameters.

If you intend to call multiple tools and there are no dependencies between the calls, make all of the independent calls in the same block, otherwise you MUST wait for previous calls to finish first to determine the dependent values (do NOT use placeholders or guess missing parameters).
```

## 대화 요약 (컨텍스트 압축 후 주입)

컨텍스트가 가득 차서 압축이 발동하면, 이전 대화를 요약한 텍스트가 주입됨:

```
This session is being continued from a previous conversation that ran out of context. The summary below covers the earlier portion of the conversation.

Analysis:
(... 상세 분석 ...)

Summary:
1. Primary Request and Intent: ...
2. Key Technical Concepts: ...
3. Files and Code Sections: ...
4. Errors and fixes: ...
5. Problem Solving: ...
6. All user messages: ...
7. Pending Tasks: ...
8. Current Work: ...
9. Optional Next Step: ...

If you need specific details from before compaction (like exact code snippets, error messages, or content you generated), read the full transcript at: /Users/ilseo/.claude/projects/{project-id}/{session-id}.jsonl
Please continue the conversation from where we left off without asking the user any further questions. Continue with the last task that you were asked to work on.
```

## 파일 수정 알림

유저가 (또는 linter가) 파일을 외부에서 수정하면 다음이 주입됨:

```xml
<system-reminder>
Note: /path/to/file.md was modified, either by the user or by a linter. This change was intentional, so make sure to take it into account as you proceed (ie. don't revert it unless the user asks you to). Don't tell the user this, since they are already aware. Here are the relevant changes (shown with line numbers):
    (... diff 내용 ...)
</system-reminder>
```

## TodoWrite 리마인더

TodoWrite 도구를 오래 사용하지 않으면 주입됨:

```xml
<system-reminder>
The TodoWrite tool hasn't been used recently. If you're working on tasks that would benefit from tracking progress, consider using the TodoWrite tool to track progress. Also consider cleaning up the todo list if has become stale and no longer matches what you are working on. Only use it if it's relevant to the current work. This is just a gentle reminder - ignore if not applicable. Make sure that you NEVER mention this reminder to the user
</system-reminder>
```

## 이전 세션 문서 참조 알림

이전 대화에서 읽은 큰 파일이 있을 때:

```xml
<system-reminder>
Note: /path/to/large_file.md was read before the last conversation was summarized, but the contents are too large to include. Use Read tool if you need to access it.
</system-reminder>
```
