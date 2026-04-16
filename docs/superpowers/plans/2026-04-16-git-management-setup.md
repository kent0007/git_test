# Git自動管理ワークフロー セットアップ 実装計画

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** ClaudeがGitを全自動管理し、ユーザーはVS Code Git Graphで眺めながらバイブコーディングできる環境を構築する

**Architecture:** プロジェクトルートのCLAUDE.mdにGit管理ルールを記述し、Claudeがブランチ作成→commit→PR作成を自動で行う。GitHub CLIを使いPRをコマンドラインから作成。VS Code Git Graph拡張で常にブランチ図を可視化する。

**Tech Stack:** Git, GitHub CLI (gh), VS Code Git Graph拡張, CLAUDE.md

---

## ファイル構成

| ファイル | 役割 |
|---|---|
| `CLAUDE.md` | Claudeへのgit管理ルール指示書（新規作成） |
| `.gitignore` | Gitで追跡しないファイルの設定（新規作成） |
| `README.md` | プロジェクトの説明（新規作成） |

---

## Task 1: VS Code Git Graph 拡張をインストールする（手動）

**Files:**
- なし（VS Codeの拡張機能設定）

- [ ] **Step 1: VS Codeの拡張機能タブを開く**

VS Code左サイドバーの「🧩」（拡張機能）アイコンをクリック

- [ ] **Step 2: "Git Graph" を検索してインストール**

検索欄に `Git Graph` と入力 → 作者が `mhutchie` のものを選択 → 「インストール」をクリック

- [ ] **Step 3: インストール確認**

VS Code左サイドバーの「🌿」（ソース管理）アイコンをクリック → 「Git Graph を開く」が表示されることを確認

> ✅ 「Git Graph を開く」ボタンが見えればOK。まだブランチがほぼない状態でOK。

---

## Task 2: .gitignore を作成する

**Files:**
- Create: `.gitignore`

- [ ] **Step 1: .gitignore を作成する**

```
# ブラウザプレビュー用の一時ファイル
.superpowers/

# OS生成ファイル
.DS_Store
Thumbs.db

# エディタ設定
.vscode/settings.json

# 依存関係（後でプロジェクトが増えたとき用）
node_modules/
__pycache__/
*.pyc
```

- [ ] **Step 2: .claude ディレクトリも除外されているか確認**

`.claude/` ディレクトリがある場合、機密情報が含まれる可能性があるため追加:

```
# Claude Code プロジェクト設定（機密情報を含む可能性）
.claude/
```

- [ ] **Step 3: commit**

```bash
git add .gitignore
git commit -m "chore: .gitignoreを追加"
```

期待される出力:
```
[master xxxx] chore: .gitignoreを追加
 1 file changed, 13 insertions(+)
```

---

## Task 3: README.md を作成する

**Files:**
- Create: `README.md`

- [ ] **Step 1: README.md を作成する**

```markdown
# git_test

Claude Codeによるgit自動管理のテストプロジェクト。

## このプロジェクトについて

- Claudeがブランチ作成・commit・PR作成をすべて自動で管理する
- VS Code Git Graph でブランチの状態を視覚的に確認できる
- ユーザーはGitHubでPRを承認するだけでOK

## ブランチ戦略

- `main` - 安定版。常に動くコード
- `feature/<名前>` - 新機能の開発ブランチ（Claudeが自動作成）
- `fix/<内容>` - バグ修正ブランチ（Claudeが自動作成）

## commit メッセージ形式

- `feat:` 新機能追加
- `fix:` バグ修正
- `docs:` ドキュメント更新
- `chore:` 設定・環境変更
```

- [ ] **Step 2: commit**

```bash
git add README.md
git commit -m "docs: READMEを追加"
```

---

## Task 4: CLAUDE.md を作成する

**Files:**
- Create: `CLAUDE.md`

- [ ] **Step 1: CLAUDE.md を作成する**

```markdown
# プロジェクトルール

## Git管理ルール

### ブランチ戦略
- **mainブランチには直接commitしない**
- 新機能の実装 → `feature/<機能名>` ブランチを作成してから始める
- バグ修正 → `fix/<内容>` ブランチを作成してから始める
- ブランチ名は英語のkebab-case（例: `feature/login-form`, `fix/auth-error`）

### commitのタイミング
- 機能が動作確認できた単位でcommitする
- 中途半端な実装・エラーが出ている状態ではcommitしない

### commitメッセージ形式（Conventional Commits）
- `feat: 〇〇を追加` - 新機能
- `fix: 〇〇を修正` - バグ修正
- `docs: 〇〇を更新` - ドキュメント
- `chore: 〇〇` - 設定・環境変更
- メッセージは日本語でOK

### 機能完成後の必須フロー
1. 変更をcommitしてGitHubへpush (`git push`)
2. `gh pr create` でPRを作成する
   - タイトル: 日本語で何をしたか
   - 本文: 変更内容・確認方法を日本語で記載
3. ユーザーに以下を伝える:
   - 「✅ PRを作成しました → [GitHub URL]」
   - 「GitHubを開いて『Merge pull request』を押してください」

### git操作のたびに必ずやること
- 操作後に現在のブランチ名を日本語で伝える（例:「今は feature/login ブランチにいます」）
- 「VS Code Git Graphで確認してみてください」と促す
- 何をしたかを一言で説明する（例:「ログインフォームの実装が完了したのでcommitしました」）

### GitHub CLIが未認証の場合
`gh auth login` を実行してブラウザでGitHubにログインするようユーザーに案内する
```

- [ ] **Step 2: commit**

```bash
git add CLAUDE.md
git commit -m "chore: CLAUDE.mdにgit管理ルールを追加"
```

---

## Task 5: GitHub CLI をインストール・認証する

**Files:**
- なし（ツールのインストール）

- [ ] **Step 1: GitHub CLI をインストールする（winget 使用）**

PowerShell または コマンドプロンプトで実行:

```powershell
winget install --id GitHub.cli
```

インストール後、新しいターミナルを開いて確認:

```bash
gh --version
```

期待される出力:
```
gh version 2.x.x (2026-xx-xx)
```

- [ ] **Step 2: GitHub にログインする**

```bash
gh auth login
```

対話形式で以下を選択:
1. `GitHub.com` を選択
2. `HTTPS` を選択
3. `Login with a web browser` を選択
4. ブラウザが開くので GitHub アカウントでログインして認証

- [ ] **Step 3: 認証確認**

```bash
gh auth status
```

期待される出力（ユーザー名は実際のものに変わる）:
```
github.com
  ✓ Logged in to github.com as <ユーザー名>
  ✓ Git operations for github.com configured to use https protocol
```

---

## Task 6: GitHub リポジトリを作成して push する

**Files:**
- なし（GitHubの設定）

- [ ] **Step 1: GitHubにリポジトリを作成する**

```bash
cd /c/Users/nishi/cowork/test/20260416/git_test
gh repo create git_test --public --source=. --remote=origin --push
```

オプション説明:
- `--public` : 公開リポジトリ（`--private` にすれば非公開）
- `--source=.` : 現在のディレクトリを使用
- `--remote=origin` : リモート名を `origin` に設定
- `--push` : 既存のcommitをpush

期待される出力:
```
✓ Created repository <ユーザー名>/git_test on GitHub
  https://github.com/<ユーザー名>/git_test
✓ Added remote https://github.com/<ユーザー名>/git_test.git
✓ Pushed commits to https://github.com/<ユーザー名>/git_test.git
```

- [ ] **Step 2: GitHubでリポジトリを確認する**

ブラウザで `https://github.com/<ユーザー名>/git_test` を開いてコミット履歴が見えることを確認。

- [ ] **Step 3: ユーザーに確認してもらう**

ユーザーにGitHubのURLを伝え、リポジトリが作成されていることを確認してもらう。

---

## Task 7: 動作確認 - ワークフローをテストする

**Files:**
- Create: `hello.md`（確認用、後でPR経由で削除しても可）

*このタスクはワークフロー全体が正しく動くかを確認するためのE2Eテスト*

- [ ] **Step 1: feature ブランチを作成する**

```bash
git checkout -b feature/hello-world
```

期待される出力:
```
Switched to a new branch 'feature/hello-world'
```

ユーザーへ: 「✅ `feature/hello-world` ブランチを作成しました。VS Code Git Graphで確認してみてください。」

- [ ] **Step 2: テスト用ファイルを作成してcommitする**

```markdown
# Hello World

ワークフローの動作確認用ファイルです。
このファイルがPR経由でmainに入ればセットアップ成功！
```

```bash
git add hello.md
git commit -m "feat: 動作確認用ファイルを追加"
```

ユーザーへ: 「✅ commitしました。VS Code Git Graphでブランチが分岐しているのを確認してみてください。」

- [ ] **Step 3: GitHub に push する**

```bash
git push -u origin feature/hello-world
```

期待される出力:
```
Branch 'feature/hello-world' set up to track remote branch 'feature/hello-world' from 'origin'.
```

- [ ] **Step 4: Pull Request を作成する**

```bash
gh pr create \
  --title "動作確認: hello-worldファイルを追加" \
  --body "## 変更内容
ワークフロー動作確認のためのサンプルファイルを追加しました。

## 確認方法
このPRをMergeすると \`hello.md\` が main ブランチに追加されます。"
```

期待される出力:
```
https://github.com/<ユーザー名>/git_test/pull/1
```

ユーザーへ:
「✅ PRを作成しました → 上記のURL
GitHubを開いて『Merge pull request』ボタンを押してください！」

- [ ] **Step 5: Merge後の確認**

ユーザーがGitHubでMergeしたら:

```bash
git checkout main
git pull origin main
git log --oneline --graph --all
```

期待される出力:
```
*   Merge pull request #1 from .../feature/hello-world
|\
| * feat: 動作確認用ファイルを追加
|/
* chore: CLAUDE.mdにgit管理ルールを追加
* docs: READMEを追加
* chore: .gitignoreを追加
* docs: git自動管理ワークフローの設計書を追加
```

ユーザーへ: 「🎉 セットアップ完了！これで今後はClaudeが自動でこのフローを繰り返します。VS Code Git Graphで確認してみてください。」
