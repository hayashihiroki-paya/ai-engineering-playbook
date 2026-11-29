# AI Engineering Playbook

Codex、GitHub Copilot Chat、ChatGPT Projects、将来的な Claude Code で再利用する Skills、Agents、チェックリストを管理する資産リポジトリです。Skills は標準的な `SKILL.md` フォルダとして、Agents は共通ワークフローとツール別の登録ファイルとして用意します。必要なものだけ選び、対象プロジェクトへコピーして使えます。

## Overview

このリポジトリはプロンプト集ではありません。レビューの観点、手順、出力形式を、繰り返し使える開発資産として管理します。各資産には用途、依存する Skill、配置先、必要なツールを記載します。

## Philosophy

- 複数のツールで共有できる Markdown と標準 Skill 形式を基本にします。
- Skill は一つの目的に集中させ、フォルダ単位でコピーできる形にします。
- Agent は共通のワークフローを保ち、ツール固有の登録形式は薄いアダプターにします。
- 指摘には確認できる根拠と実行可能な修正案を添えます。確認できない内容は未確認とします。
- アクセシビリティと利用者のタスク完了を優先します。

## Repository Structure

```text
.
├── agents/
│   ├── README.md
│   ├── ui-review-agent/
│   │   ├── README.md
│   │   ├── codex/SKILL.md
│   │   ├── copilot/ui-review-agent.agent.md
│   │   ├── claude-code/ui-review-agent.md
│   │   └── chatgpt-project-instructions.md
│   └── release-review-agent/       # 同じ形式のリリース前レビュー Agent
├── skills/
│   ├── accessibility-review/SKILL.md
│   ├── digital-agency-review/SKILL.md
│   ├── playwright-ui-review/SKILL.md
│   └── refactoring-review/SKILL.md
├── checklists/pr-review.md
├── examples/README.md
├── .github/copilot-instructions.md
├── .codex/instructions.md
├── AGENTS.md
├── LICENSE
└── README.md
```

## Skills

各 Skill は `SKILL.md` を含むフォルダです。フォルダ全体をコピーして利用します。

| Skill | 用途 |
| --- | --- |
| [accessibility-review](skills/accessibility-review/SKILL.md) | WCAG 2.2 を考慮したアクセシビリティ確認 |
| [digital-agency-review](skills/digital-agency-review/SKILL.md) | デジタル庁デザインシステムを参考にした画面・サービス確認 |
| [refactoring-review](skills/refactoring-review/SKILL.md) | 振る舞いを保つリファクタリングの確認 |
| [playwright-ui-review](skills/playwright-ui-review/SKILL.md) | Playwright MCP を使ったブラウザー上の UI 確認 |

### Copying a Skill

対象プロジェクトに Skill のフォルダを配置します。

| 利用先 | コピー先 |
| --- | --- |
| Codex | `.agents/skills/<skill-name>/` |
| GitHub Copilot | `.agents/skills/<skill-name>/` または `.github/skills/<skill-name>/` |
| Claude Code | `.claude/skills/<skill-name>/` |
| ChatGPT Projects | `SKILL.md` を Project の参照資料に追加し、必要なら本文を Project instructions から参照 |

Copilot と Claude Code は `SKILL.md` を含む Agent Skills 形式をサポートします。[Copilot Skill の配置](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)・[Claude Code Skills](https://code.claude.com/docs/en/skills)。Codex はリポジトリ内の `.agents/skills/` を検出します。[Codex Skills](https://developers.openai.com/codex/skills)

## Agents

Agent パッケージには共通ワークフロー、ツール別アダプター、コピー手順を含めます。各 Agent の `README.md` に依存 Skill とインストール先があります。

- [ui-review-agent](agents/ui-review-agent/README.md): アクセシビリティ、デジタル庁デザインシステムの観点、Playwright による UI 確認。
- [release-review-agent](agents/release-review-agent/README.md): UI、アクセシビリティ、モバイル、Playwright のリリース前確認。

GitHub Copilot と Claude Code の Agent 登録形式はそれぞれのアダプターファイルを使います。Codex では、同じワークフローを呼び出し可能な Skill としてコピーします。ChatGPT Projects では Project instructions と参照資料を設定します。

## Using with Codex

Codex 用の Skill を `.agents/skills/` にコピーすると、Skill として選んで実行できます。Agent パッケージの `codex/SKILL.md` は、その Agent ワークフローを Codex で呼び出すための入口です。

リポジトリ共通の Codex 指示はルートの `AGENTS.md` に置きます。`.codex/instructions.md` は他の環境へコピーする際の指示テンプレートです。

## Using with GitHub Copilot Chat

`.github/copilot-instructions.md` は、このリポジトリでの共通指示です。対象プロジェクトでは必要に応じて同ファイルをコピーします。Skill は指定先にフォルダごと配置し、Agent はパッケージ内の `copilot/*.agent.md` を `.github/agents/` にコピーします。Agent の選択や Skill の自動利用可否は、Copilot のクライアントと機能に依存します。

## Using with ChatGPT Projects

必要な Skill の `SKILL.md` と Agent パッケージの説明を Project の参照資料に追加します。Agent パッケージの `chatgpt-project-instructions.md` を Project instructions に貼り付けてください。各依頼では対象範囲と確認に使える環境を指定します。Projects はファイルと instructions を会話の共通コンテキストとして利用できます。[Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)

## Using with Claude Code

Skill フォルダは `.claude/skills/` に、Agent ファイルは `.claude/agents/` に配置します。Agent の frontmatter で必要な Skill を指定して読み込ませます。バージョンや組織設定で読み込み動作が異なる場合は、対象環境で確認してください。

## Playwright Workflow

Playwright MCP を利用できる環境では、次の順に実ブラウザー上の画面を確認します。

1. プロジェクト固有の手順を確認して開発サーバーを起動し、localhost の対象 URL を開く。
2. 主要な画面と利用フローを操作し、デスクトップのスクリーンショットを取得する。
3. モバイル相当のビューポートでも表示し、欠落、重なり、横スクロール、文字と操作領域を確認してスクリーンショットを取得する。
4. Tab、Shift+Tab、Enter、Space、Escape などでキーボード操作とフォーカス表示を確認する。
5. コンソールエラーや操作失敗を調べ、`playwright-ui-review` の観点でレビューする。
6. 指摘に画面、操作、ビューポートなどの根拠を添える。実施できない確認は未確認とする。

起動コマンドや URL は対象プロジェクトの手順を確認してから使います。

## Review Standards

- **根拠:** 問題箇所、再現手順、画面またはコード上の事実を示す。
- **優先度:** `P0` は利用やリリースを重大に阻害、`P1` は主要機能や利用者に大きく影響、`P2` は限定的な影響、`P3` は軽微な改善提案。
- **修正案:** 原因に対する具体的な案と、必要なら影響範囲・再確認方法を示す。
- **適用可能性:** WCAG 2.2 やデジタル庁デザインシステムは参考基準とし、根拠のない適合宣言をしない。
- **未確認:** ツール・権限・環境の制約で確認できない項目と理由を記録する。

## Checklists

[PR Review Checklist](checklists/pr-review.md) にアクセシビリティ、モバイル、キーボード、エラーハンドリング、レスポンシブ確認をまとめています。

## Examples

`examples/` に、資産の適用例や匿名化したレビュー結果を追加します。対象、前提、使った資産、結果を記録し、秘密情報や個人情報を含めないでください。

## Roadmap

- 各資産のコピー手順と依存関係を整える。
- Skill と Agent アダプターの形式を、Codex、Copilot、ChatGPT Projects、Claude Code で確認する。
- 実例をもとにレビュー観点と出力形式を継続的に改善する。
- 導入を簡単にするスクリプトを、必要性が確認できた段階で追加する。

## License

本リポジトリは [MIT License](LICENSE) の下で公開します。
