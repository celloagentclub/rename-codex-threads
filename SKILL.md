---
name: rename-codex-threads
description: Read Codex thread or conversation content and rename thread titles into concise purpose-based summaries, usually around 8-12 Chinese characters. Use when the user asks to rename the current Codex conversation, summarize thread titles, batch organize recent Codex threads, or turn first-message titles into short labels that explain what each conversation is for.
---

# Rename Codex Threads

## Overview

Use this skill to turn verbose Codex thread titles into short, useful labels based on the actual conversation content.
Prefer Codex thread tools such as `list_threads`, `read_thread`, and `set_thread_title`; do not read or modify Codex internal databases or JSONL files to rename threads.

## Workflow

1. Identify the target scope:
   - For "current conversation", use `list_threads` with a small limit and match the active/recent thread. If uncertain, ask or show candidates.
   - For "recent conversations", use `list_threads` with the requested limit or a conservative default such as 10.
   - For a specific thread id, use that id directly.
2. Read each target thread with `read_thread` before generating a title.
   - Start with recent turns.
   - Page older turns only when recent summaries do not reveal the thread's purpose.
   - Do not include large tool outputs unless they are necessary for understanding the task.
3. Generate one concise Chinese title per thread.
4. For batch renames, show a preview mapping first and wait for explicit confirmation before calling `set_thread_title`.
5. For a single clearly identified thread, if the user explicitly asked to rename it, call `set_thread_title` after reading the thread and choosing the title.
6. Report what changed with thread id, old title if available, and new title.

## Title Rules

- Use Simplified Chinese unless the existing thread is clearly English-only or the user requests another language.
- Aim for 8-12 Chinese characters; allow slightly longer titles when needed for clarity.
- Describe the thread's purpose or deliverable, not the first sentence.
- Prefer concrete nouns and verbs: `构建线程改名技能`, `优化VOC分析包`, `视频产品替换素材`.
- Avoid vague titles such as `问题处理`, `项目讨论`, `资料整理`, `继续优化`.
- Avoid sensational, marketing-style, or cute titles.
- Remove or generalize sensitive details:
  - Do not expose keys, tokens, account names, private customer names, exact local paths, or confidential business details.
  - Use safe categories such as `支付接口排查`, `客户反馈分析`, `本地环境修复`.
- Keep titles scannable in a narrow sidebar. Avoid punctuation unless it improves readability.

## Confirmation Rules

- Rename directly only when all are true:
  - The target thread is unambiguous.
  - The user explicitly asked to rename/apply/update the title.
  - The generated title is low-risk and does not contain sensitive information.
- Preview first when any are true:
  - More than one thread will be renamed.
  - The target scope is fuzzy, such as "all these" or "recent ones" without a count.
  - The title requires judgment between multiple possible purposes.
  - The old title already appears meaningful and overwriting it may lose information.

Use a compact preview format:

```text
thread-id-short  旧标题摘要 → 新标题
```

## Tool Use

- If thread tools are not already available, use tool discovery for `list_threads`, `read_thread`, and `set_thread_title`.
- Use `list_threads` for discovery and candidate selection.
- Use `read_thread` as the source of truth for content and intent.
- Use `set_thread_title` only for the final confirmed title.
- Never call `set_thread_title` as a probe or test.
- Never edit Codex storage files, SQLite databases, JSONL logs, or app state directly for this task.

## Examples

Good short titles:

- `构建线程改名技能`
- `优化VOC分析包`
- `视频产品替换素材`
- `前端截图验收流程`
- `Codex历史恢复`
- `飞书审批排查`

Weak titles to avoid:

- `继续做这个事情`
- `用户问题讨论`
- `项目优化记录`
- `很重要的任务`
