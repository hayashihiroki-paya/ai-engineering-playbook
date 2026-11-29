# release-review-agent

リリース候補を UI、アクセシビリティ、モバイル、Playwright の観点から確認し、根拠と未確認事項をまとめます。レビューのみを行い、コードは変更しません。

## Required Skills

- [accessibility-review](../../skills/accessibility-review/)
- [digital-agency-review](../../skills/digital-agency-review/)
- [playwright-ui-review](../../skills/playwright-ui-review/)

## Install

| 利用先 | Agent ファイルのコピー先 | 呼び出し方 |
| --- | --- | --- |
| Codex | `codex/SKILL.md` を `<project>/.agents/skills/release-review-agent/SKILL.md` にコピー | Skill `release-review-agent` を指定 |
| GitHub Copilot | `copilot/release-review-agent.agent.md` を `<project>/.github/agents/release-review-agent.agent.md` にコピー | Copilot の Agent 一覧から選択 |
| Claude Code | `claude-code/release-review-agent.md` を `<project>/.claude/agents/release-review-agent.md` にコピー | `release-review-agent` subagent を指定 |
| ChatGPT Projects | `chatgpt-project-instructions.md` を Project instructions に貼り付け | 対象 Skill の `SKILL.md` を Project の参照資料に追加して依頼 |

Skill の配置先は Codex と GitHub Copilot では `.agents/skills/<skill-name>/`、Claude Code では `.claude/skills/<skill-name>/` です。Skill は各フォルダごとコピーしてください。ChatGPT Projects では依存 Skill の `SKILL.md` も参照資料に追加します。

## Requirements

- Playwright MCP による操作確認には、利用環境への MCP 接続と起動済みの対象アプリが必要です。
- 対象プロジェクトの README 等からサーバー起動方法と URL を確認します。
- モバイル表示はモバイル相当のビューポートで確認します。
- MCP や実行環境が使えない項目は未確認と報告します。

## Output

UI レビュー、アクセシビリティ確認、モバイル確認、Playwright 動作確認ごとに結果をまとめます。問題には優先度、箇所、根拠、利用者またはリリースへの影響、修正案を含めます。最後に未確認項目と理由を示します。
