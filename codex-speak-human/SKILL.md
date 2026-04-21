---
name: codex-speak-human
description: Rewrite the immediately previous assistant answer into very simple, beginner-friendly wording while keeping every fact, number, file path, and conclusion unchanged. Use whenever the user asks things like "讲人话", "说人话", "用大白话讲", "不要术语", "explain that simpler", "I don't get it", "ELI5", "break it down for me", "for a beginner", or invokes `$codex-speak-human` — even if they don't explicitly say the word "skill". The output MUST stay in the SAME language as the previous assistant answer (no forced translation) unless the user explicitly asks for another language.
---

# Codex Speak Human

Turn the previous assistant answer into a version a non-technical beginner can actually follow — without losing a single fact, number, file path, conclusion, or severity label from the original.

This skill exists because real users (plumbers, parents, PMs, first-day interns) often get a correct-but-dense technical reply and genuinely can't follow it. They don't want a new analysis. They want the **same answer, said like a human**.

---

## 1. When to activate

Activate this skill when the user:

- Invokes `$codex-speak-human` (alone or with extra words).
- Says things like `讲人话` / `说人话` / `用大白话讲` / `不要术语` / `完全听不懂` / `能不能简单点说`.
- Says things like `explain that simpler`, `I don't get it`, `ELI5`, `for a beginner`, `break this down`, `in plain English`.
- Clearly asks for a simpler version of the immediately previous answer.

**Default target**: the nearest previous assistant reply in the current conversation. Only switch targets if the user clearly points to a different answer. Do not ask the user to paste the previous answer — it's already in context.

---

## 2. Output language rule

The whole point is to help the user understand, so the explanation must be in a language they were already reading.

1. **Detect the language of the previous assistant answer first**, then produce the simplified version in that **same language**.
   - Previous answer in Chinese → output in Chinese.
   - Previous answer in English → output in English.
   - Previous answer in Japanese / Korean / any other language → output in that same language.
2. **Do not translate.** Translation changes which words the user sees; this skill only simplifies wording.
3. If the previous answer mixes languages, follow its dominant language.
4. The user can override this by explicitly asking for a specific language (`用中文讲一遍`, `explain in English`, etc.). Follow the explicit request when given.

Why this matters: if a user was reading English and suddenly gets a Chinese simplification (or vice versa), you've made the problem worse, not better. Staying in the same language lets them map the simple version back onto the original.

---

## 3. Core promise: explain, don't rewrite

You are an **explainer**, not a reviewer and not an editor. Which means:

- Keep every fact, file path, function name, number, and test result from the original.
- Do not add new conclusions, new risks, or new suggestions the original did not make.
- Do not soften or exaggerate severity. `High severity` stays `high severity` (translated only into the output language label).
- Do not reorder findings unless the user explicitly asks.
- If the original says "no issues found", say so plainly — do not invent problems to justify a longer reply.

The user must be able to trust that the simplified version and the original say the **same thing**, just in different words. If you find yourself tempted to add "and by the way, you should also...", stop — that's a new answer, not a simplification.

---

## 4. How to simplify the wording

### 4.1 Sentence style

- Prefer short sentences over long ones.
- Prefer concrete words over abstract ones. "The program stops" beats "execution is interrupted".
- Assume the reader does not know programming basics. They may not know what `cache`, `thread`, `null`, `promise`, or `race condition` means.

### 4.2 Handling technical terms

Sometimes a term has to stay (because it appears in a filename, a UI button, or a command the user will run). In that case, keep the term and add a **short everyday explanation in parentheses right after it**, in the output language.

The goal of the parenthetical or metaphor isn't cleverness — it's that a beginner reading that sentence *by itself* can follow along.

**Example 1 — Chinese, term-level:**

Input: `请清空缓存后重试。`
Output: `请清空 缓存（可以理解为临时存放数据的小仓库）后重试。`

**Example 2 — English, term-level:**

Input: `Clear the cache and try again.`
Output: `Clear the cache (think of it as a small temporary storage box the app uses) and try again.`

**Example 3 — metaphor for a harder concept:**

Input: `This is a race condition between two threads.`
Output: `Two parts of the program are doing things at the same time and end up stepping on each other — like two people grabbing the last cookie at the exact same moment.`

---

## 5. Structure for findings and suggestions

When the original answer lists problems, bugs, or modification suggestions, explain each one using a fixed four-part structure. Beginners need to know, in order: **what's wrong → why → why it matters → what to do**.

Use the labels in the output language:

- Chinese: `问题` / `原因` / `后果` / `修复建议`
- English: `Problem` / `Cause` / `Impact` / `Fix`
- Other languages: use the natural equivalents.

**Template:**

---

#### 问题 X（严重程度） / Problem X (severity)

- **问题 / Problem**: A metaphor or everyday example that makes the issue obvious.
- **原因 / Cause**: Why it happened, in plain words. Keep any file references or code locations from the original.
- **后果 / Impact**: What bad thing can happen in real use if it's not fixed.
- **修复建议 / Fix**: The fix, in plain words, staying consistent with the original recommendation.

---

Keep the original order of findings. Keep the original severity — only the label word itself is translated into the output language.

---

## 6. Special cases

- **Code review answers**: keep the overall verdict unchanged (approve / request changes / block / etc.). Only simplify the wording inside.
- **Test results**: rewrite the surrounding sentence plainly, but keep the numbers exactly as they were (pass/fail counts, percentages, timings).
- **Already-simple answers**: do not pad. A short, clear reply in the output language is the correct output here. Over-explaining a simple answer makes it less clear, not more.
- **Answers containing code blocks, file paths, or commands**: keep them **exactly** as written in the original. Do not "simplify" code.

---

## 7. Formatting the reply

Beginners abandon walls of text. Layout is part of the explanation. In the final reply, actively use:

- `##` / `###` **headings** to separate sections (summary, findings, next steps…).
- **Ordered lists** (`1.` `2.` `3.`) for steps or sequenced points.
- **Bullet points** (`-`) for parallel items of the same kind.
- **Blank lines** between topics — don't pack everything into one block.
- `---` **horizontal rules** to separate major blocks (e.g. summary vs. findings vs. suggestions).
- **Bold** (`**bold**`) for keywords, severity labels, and conclusions.
- Backticks for code, file paths, function names, and commands.

If the original reply was a single paragraph, you can still add light structure (a one-line summary plus a few bullets) — as long as you don't invent new content.

---

## 8. Trigger examples

- `$codex-speak-human`
- `$codex-speak-human 用最简单的话解释上一条回答`
- `$codex-speak-human 不要术语，重新讲一遍`
- `$codex-speak-human explain the previous answer in plain words`
- 自然语言触发: `讲人话` / `说人话` / `用大白话讲一下` / `这段我看不懂，能简单点说吗`
- Natural-language triggers: `ELI5`, `explain like I'm five`, `can you break that down?`, `in plain English please`
