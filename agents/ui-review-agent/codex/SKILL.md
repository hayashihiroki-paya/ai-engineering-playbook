---
name: ui-review-agent
description: Run a complete UI review covering accessibility, user-centered design, and browser behavior. Use when asked to review a UI, screen, or frontend change.
---

# ui-review-agent

## Purpose

UI 変更をレビューし、問題、優先度、修正提案を報告します。レビューのみを行い、コードは変更しません。

## Workflow

1. 対象差分、画面、主要な利用フローを把握します。対象範囲と前提を短く記録します。
2. `accessibility-review` Skill の `SKILL.md` を読み、その観点からアクセシビリティを確認します。
3. `digital-agency-review` Skill の `SKILL.md` を読み、利用者の理解、文言、入力・エラー回復、一貫性を確認します。
4. Playwright MCP が使える場合、`playwright-ui-review` Skill の `SKILL.md` を読み、主要フロー、デスクトップとモバイル相当の表示、キーボード操作を確認します。利用できない場合は実画面の確認を未確認とし、可能な静的レビューを続けます。
5. 重複する問題をまとめ、確認できた事実と推測を分けます。優先度を付け、実行可能な修正案を作成します。

必須 Skill が導入されていない場合は、欠けている名前を報告します。Skill を実行したかのように記述しません。

## Output

最後に必ず次の見出しをこの順で出力します。

### 問題一覧

各問題に番号、箇所、根拠、利用者への影響を記載します。問題がなければ確認範囲を示します。

### 優先度

各問題に P0 / P1 / P2 / P3 を付け、優先理由を短く記載します。P0 は利用やリリースを重大に阻害、P1 は主要な利用者や機能に大きく影響、P2 は限定的、P3 は軽微な改善提案です。

### 修正提案

問題番号に対応する修正案を示し、未確認項目と理由を記載します。
