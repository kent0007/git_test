# Tips — 学びと知見

## 2026-04-16

### GitHub CLI（gh）のWindowsインストール
- `winget install --id GitHub.cli`（大文字小文字・スペルに注意。`Github.cll`はNG）
- インストール後は**ターミナルを新しく開き直さないとPATHが反映されない**
- 認証: `gh auth login` → HTTPS → Login with a web browser → ブラウザでコード入力

### CLAUDE.mdによるgit自動管理の仕組み
- Claude Codeはプロジェクトフォルダを開くたびにCLAUDE.mdを自動で読む
- CLAUDE.mdにgitルールを書いておくことで、毎回指示しなくても自動でgit管理してくれる
- **スコープ**: プロジェクト直下の`CLAUDE.md` → そのプロジェクトのみ有効
- **グローバル化**: `C:\Users\<ユーザー名>\.claude\CLAUDE.md` に書くと全プロジェクトに適用

### VS Code Git Graph の開き方
- 左サイドバー「🌿」（ソース管理）→「Git Graph を開く」
- Gitリポジトリ（git init済み）のフォルダを開いていないと表示されない

### GitHubリポジトリの作成（既存ローカルリポジトリから）
```bash
gh repo create <リポジトリ名> --public --source=. --remote=origin --push
```
- `--public` を `--private` にすれば非公開
- これ1コマンドでリポジトリ作成・リモート設定・push が全部できる

### Merge後のローカル同期（CLAUDE.mdに含まれているが覚えておく）
```bash
git checkout main
git pull origin main
git branch -d feature/<ブランチ名>
```

### PRを重複して作らないためのチェック
```bash
gh pr list --head $(git branch --show-current)
```
→ 結果があれば既存PRのURLを使う。なければ `gh pr create` する

### git commitのユーザー名・メール設定
- `git config user.name "名前"` / `git config user.email "メール"` でプロジェクト単位に設定
- GitHubアカウントと一致させると、GitHubの草（Contributions）に反映される
- グローバルに設定するなら `--global` フラグを追加
