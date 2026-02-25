# Git 상태 (gitStatus)

> `gitStatus:` 커스텀 레이블 접두사로 시작. 세션 시작 시점의 스냅샷.

---

```
gitStatus: This is the git status at the start of the conversation. Note that this status is a snapshot in time, and will not update during the conversation.
Current branch: dev

Main branch (you will usually use this for PRs): main

Status:
M app/routers/chat.py
 M app/services/agent.py
 M app/services/deep_agent.py
 M app/services/deep_agent_v3.py
 M app/services/free_agent.py
 M app/services/gmarket_tools.py
 M app/services/handoff_agent.py
 M app/services/handoff_agent_v2.py
 M app/services/handoff_agent_v3.py
 M app/services/handoff_agent_v4.py
 M app/services/handoff_agent_v5.py
 M app/services/multi_agent.py
 M app/services/shopping_tools.py
 M app/services/skills_agent.py
 M app/services/skills_agent_v2.py
 M app/services/subagents.py
 M static/js/chat.js
?? .claude/docs/claude_code_internals.md
?? app/services/image_analysis_manager.py

Recent commits:
d8216ac Add async image analysis implementation plan
62ea391 Add async image analysis design document
747efc0 d
dabac5d d
ab82caa d
```
