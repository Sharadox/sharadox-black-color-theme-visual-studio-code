# sharadox-black-color-theme-visual-studio-code

Sharadox Black, the user's minimalist dark color theme for VS Code, published on the Visual Studio Marketplace as
`Sharadox.sharadox-black-color-theme-visual-studio-code`. Repo: `github.com/Sharadox/sharadox-black-color-theme-visual-studio-code`
(public, Sharadox Verifiable Source License 0.1.0). Its light mirror, Sharadox White, lives in
`Sharadox/sharadox-white-color-theme-visual-studio-code`.

## Rules
- **Sharadox org: hands off.** Change only this repo, never org settings, rulesets or other repos.
- Branch flow: `<task>.development` is squash-merged into `development`, and `development` is merged into `index`
  through a PR that needs the **Branch flow** and **Verify** checks. Commit on the task branch without asking; merge
  only with the user's permission; delete the task branch right after it is merged into `development`.
- **Publishing:** only `index` publishes (`.github/workflows/publish.yml`, Marketplace Trusted Publishing, no token).
  A version is published once, so every release bumps `version` in `package.json` and adds a `CHANGELOG.md` entry on
  the task branch.
- Run `test/index.sh` before committing: JSONC parse, valid colors, no old palette values, exact package contents and a
  `vsce package`.
- Style: tabs (YAML: 2 spaces), `·` as text separator, commit messages are one past-tense sentence ending with a
  period. Commit email: `39776725+MicaelPiresCom@users.noreply.github.com`.

## Palette (the user's style rules, shared with their desktop)
- Highlights, borders, selections and find matches: white at 15% (`#FFFFFF26`), in the editor and the terminal.
- Floating surfaces (menus, command palette, widgets, notifications): black at 85% (`#000000D9`). Pages stay opaque
  `#000000`.
- Text `#FFFFFF`; secondary text and icons `#A1A1A1`.
- No custom red, yellow, green, blue or magenta: the few colored values (gutter marks, inline chat diff) and the syntax
  token colors (Dark+) are as in the original theme, on purpose (user decision 2026-12-02).
