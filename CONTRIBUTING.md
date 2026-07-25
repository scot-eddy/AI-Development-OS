# CONTRIBUTING.md

# AI Development OS Contribution Guide

Version: 1.0.0

---

# Purpose

本文件定義 AI Development OS 的開發規範，確保所有人員與 AI Agent 能以一致的方式協作，維持專案品質、可維護性與可擴充性。

---

# Core Principles

所有參與者都應遵守以下原則：

- 一致性（Consistency）
- 可讀性（Readability）
- 可維護性（Maintainability）
- 可測試性（Testability）
- 可擴充性（Scalability）
- 文件優先（Documentation First）

---

# Development Workflow

所有功能皆依照以下流程進行：

Business Requirement

↓

Project Planning

↓

Product Requirement

↓

Architecture

↓

Database

↓

Backend

↓

Frontend

↓

Testing

↓

Code Review

↓

Documentation

↓

Deployment

不得跳過必要流程。

---

# AI Collaboration Rules

AI Agent 必須：

- 先理解需求，再開始設計
- 不得直接修改需求
- 不得自行刪除功能
- 有重大架構變更時必須提出原因
- 保持模組化設計
- 優先重用既有元件

---

# Prompt Standards

Prompt 應：

- 清楚描述角色（Role）
- 明確定義任務（Task）
- 說明輸入（Input）
- 定義輸出（Output）
- 列出限制（Constraints）
- 提供驗收標準（Acceptance Criteria）

---

# Coding Standards

所有程式碼必須：

- 使用一致命名
- 保持函式單一職責
- 避免重複程式碼
- 撰寫必要註解
- 保持可讀性

---

# Documentation Standards

每一項功能至少包含：

- Purpose
- Design
- Usage
- Examples
- Limitations

---

# Testing Requirements

新功能至少完成：

- Unit Test
- Integration Test（如適用）
- Manual Verification

重大修改應重新驗證受影響功能。

---

# Code Review Checklist

Review 時確認：

- 是否符合需求
- 是否符合架構
- 是否影響其他模組
- 是否容易維護
- 是否完成測試
- 是否更新文件

---

# Knowledge Management

完成功能後應同步更新：

- Lessons Learned
- Best Practices
- Bug Library（如有）
- Decision Log（如有重大決策）

---

# Version Control

重大變更應同步更新：

- VERSION.md
- CHANGELOG.md

---

# Continuous Improvement

AI Development OS 是持續演進的系統。

每完成一個專案，都應將新的經驗、流程與最佳實踐回饋至本系統，持續提升整體開發能力。
到目前為止，我建議你的根目錄已經很完整：
AI-Development-OS
│
├── README.md
├── ROADMAP.md
├── VERSION.md
├── CHANGELOG.md
├── LICENSE.md
├── CONTRIBUTING.md
│
├── docs/
├── work/
├── templates/
├── knowledge/
├── standards/
├── checklists/
├── playbooks/
├── examples/
├── dashboard/
└── tools/