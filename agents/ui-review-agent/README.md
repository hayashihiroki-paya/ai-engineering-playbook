# ui-review-agent

画面や UI の差分を、アクセシビリティ、デジタル庁デザインシステムを参考にした設計、Playwright による実ブラウザー確認からレビューします。レビューのみを行い、コードは変更しません。

## Required Skills

この Agent を導入するプロジェクトへ、次の Skill フォルダもコピーしてください。

- [accessibility-review](../../skills/accessibility-review/)
- [digital-agency-review](../../skills/digital-agency-review/)
- [playwright-ui-review](../../skills/playwright-ui-review/)

## Install

| 利用先 | Agent ファイルのコピー先 | 呼び出し方 |
| --- | --- | --- |
| Codex | `codex/SKILL.md` を `<project>/.agents/skills/ui-review-agent/SKILL.md` にコピー | Skill `ui-review-agent` を指定 |
| GitHub Copilot | `copilot/ui-review-agent.agent.md` を `<project>/.github/agents/ui-review-agent.agent.md` にコピー | Copilot の Agent 一覧から選択 |
| Claude Code | `claude-code/ui-review-agent.md` を `<project>/.claude/agents/ui-review-agent.md` にコピー | `ui-review-agent` subagent を指定 |
| ChatGPT Projects | `chatgpt-project-instructions.md` を Project instructions に貼り付け | 対象 Skill の `SKILL.md` を Project の参照資料に追加して依頼 |

Skill の配置先は Codex と GitHub Copilot では `.agents/skills/<skill-name>/`、Claude Code では `.claude/skills/<skill-name>/` です。Skill は各フォルダごとコピーしてください。ChatGPT Projects では依存 Skill の `SKILL.md` も参照資料に追加します。

## Requirements

- Playwright MCP で実画面を確認する場合は、利用する環境で Playwright MCP が接続されていること。
- localhost を確認する場合は、対象プロジェクトの手順で開発サーバーを起動できること。
- Playwright MCP がない場合もコード上で確認できる項目をレビューし、実画面の確認は未確認と報告します。

## Output

結果の最後に必ず次の見出しを使います。

### 問題一覧

問題の箇所、根拠、利用者への影響を列挙します。問題がない場合は確認範囲を記します。

### 優先度

各問題に P0 / P1 / P2 / P3 を付け、優先理由を記します。

### 修正提案

問題番号に対応する実行可能な修正案を示します。未確認の項目と理由も記します。
