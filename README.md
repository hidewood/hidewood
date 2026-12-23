# Hi, I’m hidewood

**Computer science at BUPT** &nbsp;·&nbsp; [中文主页](https://github.com/hidewood/hidewood/blob/main/README.zh-CN.md) &nbsp;·&nbsp; [Blog](https://hidewood.github.io/) &nbsp;·&nbsp; [Study Hub](https://hidewood.github.io/study/)

I build desktop tools and backend services. Two of my projects live in the corner of my screen. One saves the song I’m listening to, and the other reminds me to take a break.

| | On my desktop | Try it |
| :---: | --- | --- |
| <img src="https://raw.githubusercontent.com/hidewood/NCM-Favorite-Ball/main/assets/floating_cat.png" width="72" alt="NCM Favorite Ball"> | **[NCM Favorite Ball](https://github.com/hidewood/NCM-Favorite-Ball)**<br>A floating player for NetEase Cloud Music. Skip a track, adjust the volume, or save a song to a playlist without switching windows. | [Windows ZIP](https://github.com/hidewood/NCM-Favorite-Ball/releases/latest) |
| <img src="https://raw.githubusercontent.com/hidewood/gugugaga/main/src-tauri/icons/128x128.png" width="64" alt="Gugugaga"> | **[Gugugaga](https://github.com/hidewood/gugugaga)**<br>A pixel penguin times focus sessions. It swaps its scarf for a nightcap when it’s time to rest. | [Windows installer](https://github.com/hidewood/gugugaga/releases/latest) |

## Selected work

### [Shopping Agent](https://github.com/hidewood/shopping-agent)

How should a shopping assistant handle “change the mugs, but keep the same budget”? I use a language model to interpret the request and Python to check the catalog, enforce the budget, and update the shopping plan. The [conversation examples](https://github.com/hidewood/shopping-agent/blob/main/docs/run-records.md) show how that works across turns.

### [Agent Skills](https://github.com/hidewood/agent-skills)

I keep repeatable workflows in one place so I can use them across Codex, DeepSeek Harness, and Claude Code.

| Workflow | Skills |
| --- | --- |
| Video production | [Lesson planning](https://github.com/hidewood/agent-skills/tree/main/skills/lesson-planner) · [Workout editing](https://github.com/hidewood/agent-skills/tree/main/skills/fitness-video-production) · [Voice-over](https://github.com/hidewood/agent-skills/tree/main/skills/voice-production) |
| Writing and research | [Obsidian](https://github.com/hidewood/agent-skills/tree/main/skills/obsidian-notes) · [Blog publishing](https://github.com/hidewood/agent-skills/tree/main/skills/blog-publish) · [Reviewing manuscript revisions](https://github.com/hidewood/agent-skills/tree/main/skills/academic-review) |
| Maintenance | [Finding skills](https://github.com/hidewood/agent-skills/tree/main/skills/shared-skill-index) · [Auditing skills](https://github.com/hidewood/agent-skills/tree/main/skills/skill-auditor) |

## Project directory

| Area | Repositories | Tools |
| --- | --- | --- |
| Desktop | [Music player](https://github.com/hidewood/NCM-Favorite-Ball) · [Focus timer](https://github.com/hidewood/gugugaga) | PySide6, Tauri |
| Command line | [CSV expense recorder](https://github.com/hidewood/expense-recording-tool) | C |
| AI workflows | [Agent Skills](https://github.com/hidewood/agent-skills) | Python, FFmpeg |
| Web applications | [Shopping Agent](https://github.com/hidewood/shopping-agent) · [Personalized Travel System](https://github.com/hidewood/personalized-travel-system) | FastAPI, Flask, Vue, SQLite, MySQL |
| Publishing | [Blog source](https://github.com/hidewood/hidewood.github.io) · [Earlier posts](https://github.com/hidewood/myblog/tree/main/source/_posts) | Hugo, Hexo |

## Learning and writing

I’m studying how agents recover from errors and how to test their decisions. In [Shopping Agent’s experiment report](https://github.com/hidewood/shopping-agent/blob/main/docs/experiment-report.md), I trace mistakes back to the way the model interprets requests.

I also study operating systems and parallel computing. My [Study Hub](https://hidewood.github.io/study/) keeps my schedule and review plans together. I write in English and Chinese on [my blog](https://hidewood.github.io/).
