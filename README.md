# ai-engineering-playbook

AIエージェント、スキル、レビューガイドライン、Playwright検証スクリプトを管理するリポジトリです。

主な目的:

- AI開発の再利用性向上
- コードレビュー品質の標準化
- アクセシビリティ向上
- Playwrightによる自動UI監査
- AIエージェントの継続的な改善

---

# Overview

このリポジトリでは以下を管理しています。

- Skills
- Agents
- Checklists
- Playwright Scripts
- Templates

```text
.
├─ agents/
├─ skills/
├─ checklists/
├─ playwright/
├─ templates/
└─ examples/
```

---

# Philosophy

以下の考え方を重視します。

- AIを使い捨てにしない
- レビュー観点を資産化する
- 何度でも再利用できる形で残す
- 人間とAIの共同開発を前提とする
- アクセシビリティを最優先にする

---

# Skills

個別の専門知識を定義します。

| Skill | Purpose |
|---------|---------|
| accessibility-review | WCAGレビュー |
| digital-agency-review | デジタル庁デザインシステムレビュー |
| mobile-review | モバイルUIレビュー |
| refactoring-review | リファクタリング提案 |
| security-review | セキュリティレビュー |

例:

```text
skills/
└─ digital-agency-review.md
```

---

# Agents

複数のSkillを組み合わせて利用します。

## ui-review-agent

実行内容

1. accessibility-review
2. digital-agency-review
3. mobile-review

出力

- 問題一覧
- 改善提案
- 優先順位

---

## playwright-audit-agent

実行内容

1. 画面表示
2. スクリーンショット取得
3. キーボード操作確認
4. モバイル表示確認
5. UIレビュー実施

---

# Playwright Automation

Playwright MCP用スクリプトを管理します。

```text
playwright/
├─ keyboard-navigation.ts
├─ mobile-layout.ts
├─ accessibility-smoke.ts
└─ screenshot-audit.ts
```

---

# Review Standards

レビューで参照する基準

## Accessibility

- WCAG 2.2
- WAI-ARIA

## UI/UX

- デジタル庁デザインシステム
- モバイルファースト

## Code Quality

- SOLID
- Clean Code
- TypeScript Best Practices

---

# How To Use

## Skillを使う場合

```text
digital-agency-review を使って
以下のコードをレビューしてください
```

## Agentを使う場合

```text
ui-review-agent を実行してください
```

---

# Checklist

## PR Review

- [ ] アクセシビリティ確認
- [ ] キーボード操作確認
- [ ] モバイル表示確認
- [ ] エラーメッセージ確認
- [ ] レスポンシブ確認

---

# Examples

実際の利用例を保存します。

```text
examples/
├─ nextjs/
├─ react/
├─ blazor/
└─ azure-learning-app/
```

---

# Roadmap

## v1

- [x] Skill管理
- [x] Agent管理
- [x] Playwright連携

## v2

- [ ] 自動アクセシビリティ監査
- [ ] GitHub Actions連携
- [ ] MCP統合

## v3

- [ ] AIレビュー結果の蓄積
- [ ] ベストプラクティスDB
- [ ] 自己改善型Agent

---

# License

MIT
