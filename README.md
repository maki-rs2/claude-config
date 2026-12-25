# claude-config

全プロジェクト共通の Claude Code 設定(ユーザー単位の CLAUDE.md と、そこから読み込むガイド類)。

## ファイル

- `CLAUDE.md` — 全プロジェクト共通の指示。各PCの `~/.claude/CLAUDE.md` から読み込む
- `japanese-style-guide.md` — 日本語の書き方ガイド(言葉の選び方、文章の組み立て方、言い換えの例)。`CLAUDE.md` から読み込む
- `output-styles/plain-japanese.md` — チャットの口調と、場面ごとの返答の例文。Claude Code の「出力スタイル」として読み込む。サブエージェントには届かないので、ドキュメントなどの書き方は `japanese-style-guide.md` に書く
- `unity/CLAUDE.md` — Unity 作品共通の運用ルール。`UnityProjects/CLAUDE.md` の控え
- `unity/ProjectTemplate/` — 新規 Unity 作品のテンプレート(作品用 CLAUDE.md、docs、work、エージェント定義、.gitignore、.gitattributes、SETUP.md)。`UnityProjects/_ProjectTemplate/` の控え

`unity/` の中身は控えなので、`UnityProjects` 側を直したらこちらにもコピーしてコミットする。

## 新しいPCでのセットアップ

PowerShell で次を実行する。

```powershell
git clone https://github.com/maki-rs2/claude-config.git "$HOME\claude-config"
New-Item -ItemType Directory -Force "$HOME\.claude" | Out-Null
Set-Content -Path "$HOME\.claude\CLAUDE.md" -Value '@~/claude-config/CLAUDE.md' -Encoding ascii
New-Item -ItemType Junction -Path "$HOME\.claude\output-styles" -Target "$HOME\claude-config\output-styles" | Out-Null
```

続けて、`~/.claude/settings.json` に `"outputStyle": "plain-japanese"` を足す。

`~/.claude/CLAUDE.md` がすでにある場合は、上書きせずに中身をこのリポジトリの `CLAUDE.md` へ移してから実行する。

## 更新

どのPCで編集しても、`git push` したあと他のPCで `git pull` すれば反映される。Claude Code は起動時に読み込むので、反映後は新しいセッションを開始する。
