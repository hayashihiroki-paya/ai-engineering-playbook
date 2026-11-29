# Agents Catalog

Agent は、複数の Skill や確認作業を組み合わせるワークフローです。各 Agent のフォルダには、共通の導入案内と利用先別のファイルがあります。

| Agent | 用途 | パッケージ |
| --- | --- | --- |
| ui-review-agent | アクセシビリティ、UI、Playwright による画面レビュー | [ui-review-agent](ui-review-agent/) |
| release-review-agent | UI、アクセシビリティ、モバイル、Playwright のリリース前レビュー | [release-review-agent](release-review-agent/) |

## Copying an Agent

1. Agent の `README.md` で必要な Skills と環境要件を確認します。
2. 依存する Skill フォルダを対象プロジェクトへ配置します。
3. 利用するツールのアダプターを、記載された配置先へコピーします。
4. 対象ツールの Agent 一覧や Skill 選択画面から利用します。

ChatGPT Projects では、Agent の `chatgpt-project-instructions.md` を Project instructions に貼り、依存 Skill の `SKILL.md` を参照資料として追加します。
