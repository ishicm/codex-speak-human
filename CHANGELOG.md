# 更新记录 / Changelog

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 规范，版本号采用 [语义化版本](https://semver.org/lang/zh-CN/)。

---

## [Unreleased]

- 暂无

---

## [1.0.0] - 2026-04-20

### 新增

- 首次发布 `codex-speak-human` Skill。
- 支持通过 `$codex-speak-human` 触发，把上一条 AI 回答改写成简体中文。
- 固定输出结构：**总结 + 问题 / 原因 / 后果 / 修复建议**。
- 强制输出简体中文，即使原回答是英文也会翻译。
- 自动使用标题、列表、加粗、分割线，让回答更易读。
- 兼容 Codex CLI / Claude Code / Cursor 的 Skills 目录结构。

### 文档

- 添加中文版 `README.md`。
- 添加英文版简介 `README.en.md`。
- 添加 MIT 许可证。
- 添加本更新记录文件。
