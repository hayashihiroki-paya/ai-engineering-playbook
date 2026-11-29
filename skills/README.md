# Skills Catalog

各 Skill は Agent Skills 形式のフォルダです。コピーする際はフォルダ全体を対象プロジェクトへ配置してください。

| Skill | 用途 | フォルダ |
| --- | --- | --- |
| accessibility-review | WCAG 2.2 を考慮したアクセシビリティ確認 | [accessibility-review](accessibility-review/) |
| digital-agency-review | デジタル庁デザインシステムを参考にした UI 確認 | [digital-agency-review](digital-agency-review/) |
| refactoring-review | 振る舞いを保つリファクタリング確認 | [refactoring-review](refactoring-review/) |
| playwright-ui-review | Playwright MCP を使った UI 操作確認 | [playwright-ui-review](playwright-ui-review/) |

## Install Locations

- Codex: `.agents/skills/<skill-name>/`
- GitHub Copilot: `.agents/skills/<skill-name>/` または `.github/skills/<skill-name>/`
- Claude Code: `.claude/skills/<skill-name>/`
- ChatGPT Projects: `SKILL.md` を Project の参照資料に追加し、必要な内容を Project instructions から指示

`SKILL.md` は `name` と `description` を含む YAML frontmatter を持ちます。追加ファイルがある場合も、インストール時にフォルダごとコピーしてください。
