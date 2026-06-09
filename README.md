# Rename Codex Threads

## 中文说明

`rename-codex-threads` 是一个 Codex skill，用来把冗长的 Codex 对话标题整理成简短、可扫描的用途摘要。

Codex 默认会把对话标题设为用户第一句话。这个 skill 会读取目标对话的实际内容，然后生成约 8-12 个汉字的短标题，例如：

- `构建线程改名技能`
- `优化VOC分析包`
- `视频产品替换素材`
- `Codex复盘规则沉淀`

它适合这些场景：

- 把当前 Codex 对话标题改短。
- 批量整理最近 N 个 Codex 对话标题。
- 根据对话内容生成“这个线程是用来干嘛的”短摘要。
- 把第一句话式长标题改成更容易在侧边栏识别的任务标签。

安全边界：

- 优先使用 Codex 线程工具：`list_threads`、`read_thread`、`set_thread_title`。
- 不直接读取或修改 Codex 内部数据库、JSONL 日志或应用状态文件。
- 批量重命名前先预览映射，用户确认后再执行。
- 标题会避免暴露密钥、账号、客户名、精确本地路径等敏感信息。

## English

`rename-codex-threads` is a Codex skill for turning long Codex conversation titles into short, scannable purpose summaries.

Codex often uses the user's first message as the thread title. This skill reads the actual target thread content and proposes concise titles, usually around 8-12 Chinese characters, such as:

- `构建线程改名技能` - build a thread-renaming skill
- `优化VOC分析包` - improve a VOC analysis package
- `视频产品替换素材` - replace product assets in video
- `Codex复盘规则沉淀` - distill Codex retrospective rules

Use it when you want to:

- Rename the current Codex thread.
- Batch organize recent Codex thread titles.
- Summarize what each conversation is for.
- Replace first-message-style long titles with useful sidebar labels.

Safety boundaries:

- Prefer Codex thread tools: `list_threads`, `read_thread`, and `set_thread_title`.
- Do not directly read or modify Codex internal databases, JSONL logs, or app state files.
- Preview batch rename mappings before applying changes.
- Avoid leaking secrets, accounts, customer names, exact local paths, or other sensitive details in titles.

## Installation

Clone this repository into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/celloagentclub/rename-codex-threads.git ~/.codex/skills/rename-codex-threads
```

Then restart or refresh Codex so the new skill is discovered.

## Usage Examples

Chinese:

```text
用 rename-codex-threads 整理我最近 20 个 Codex 对话标题
```

```text
把当前这个对话标题改成十个字左右的用途摘要
```

English:

```text
Use rename-codex-threads to preview concise titles for my recent Codex threads.
```

```text
Rename the current Codex thread based on its actual purpose.
```

## Repository Structure

```text
rename-codex-threads/
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

## Notes

This skill is a workflow skill. It does not include a standalone script because thread listing, reading, and renaming are provided by the Codex app environment.

If those thread tools are unavailable in your environment, the skill should report that the current environment does not support thread renaming instead of attempting to edit Codex storage files directly.
