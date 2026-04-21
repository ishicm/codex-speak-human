# Codex Speak Human

> Make AI speak like a human. An Agent Skill that rewrites the previous AI answer in very simple Chinese for a complete beginner.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Output](https://img.shields.io/badge/output-Simplified%20Chinese-red.svg)](#)
[![Skill](https://img.shields.io/badge/type-AI%20Agent%20Skill-blue.svg)](#)

[中文版 README →](./README.md)

---

## What is this?

**Codex Speak Human** is an Agent Skill for AI coding assistants (Codex, Claude Code, Cursor, etc.).

AI answers are often full of jargon that beginners can't understand. This skill takes the **immediately previous assistant answer** and rewrites it in very simple **Simplified Chinese** — without changing any of the facts or conclusions.

---

## Key features

- **Faithful to the original**: same facts, same severity, same recommendation.
- **Always outputs Simplified Chinese**, even if the original answer is in English.
- **Auto-explains jargon** in parentheses right after the term.
- **Readable formatting**: headings, lists, bold, horizontal rules.
- **No need to paste anything**: defaults to explaining the nearest previous answer.

---

## Installation

Drop the `codex-speak-human/` folder into your agent's skills directory:

| Agent        | Path                                         |
| ------------ | -------------------------------------------- |
| Codex CLI    | `~/.codex/skills/codex-speak-human/`         |
| Claude Code  | `~/.claude/skills/codex-speak-human/`        |
| Cursor       | `~/.cursor/skills-cursor/codex-speak-human/` |

The target directory should contain `codex-speak-human/SKILL.md` after copying.

---

## Usage

In your chat with the AI, just type:

```
$codex-speak-human
```

Or with a hint:

```
$codex-speak-human 用最简单的话解释上一条回答
$codex-speak-human 不要术语，重新讲一遍
```

The AI will rewrite its previous answer into beginner-friendly Simplified Chinese, following a fixed structure (problem / cause / consequence / fix).

---

## License

[MIT](./LICENSE)
