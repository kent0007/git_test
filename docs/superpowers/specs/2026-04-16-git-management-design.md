# Git自動管理ワークフロー 設計書

**作成日:** 2026-04-16  
**対象:** 特定プロジェクト（git_test）  
**目的:** Claude Codeによるgit自動管理＋VS Code Git Graphでの視覚的学習

---

## 概要

git・GitHub初心者がバイブコーディングを通じてgitの仕組みを自然に学べる環境を作る。Claudeがgit操作（ブランチ作成・commit・PR作成）をすべて自動で行い、ユーザーはVS Code Git Graphでブランチ図を眺めながら開発できる。

---

## アーキテクチャ

### 構成要素

| コンポーネント | 役割 |
|---|---|
| `CLAUDE.md`（プロジェクトルート） | Claudeへのgit管理ルールの指示書 |
| VS Code Git Graph 拡張 | ブランチ図をリアルタイム表示 |
| GitHub CLI（`gh`） | PRの自動作成・管理 |
| `finishing-a-development-branch` スキル | 機能完成時にPRまでの一連の流れを実行 |

---

## ブランチ戦略

```
main
 ├── feature/<機能名>   ← 新機能ごとにClaudeが自動作成
 └── fix/<内容>         ← バグ修正ごとにClaudeが自動作成
```

- `main` ブランチには直接commitしない
- 機能完成後はPR経由でmainへ統合
- ブランチ名は英語のkebab-case（例: `feature/login-form`）

---

## commitルール

### タイミング
機能が動作確認できた単位でcommitする。中途半端な状態ではcommitしない。

### メッセージ形式（Conventional Commits）

| プレフィックス | 用途 | 例 |
|---|---|---|
| `feat:` | 新機能追加 | `feat: ログインフォームを追加` |
| `fix:` | バグ修正 | `fix: 認証エラーを修正` |
| `docs:` | ドキュメント更新 | `docs: READMEを更新` |
| `chore:` | 設定・環境系 | `chore: プロジェクト初期化` |

---

## PRワークフロー

1. Claudeが `feature/<名前>` ブランチでコードを完成させる
2. commitして GitHub へ push
3. `gh pr create` でPRを自動作成（日本語タイトル＋説明文）
4. ユーザーにGitHub URLを共有し確認を促す
5. ユーザーが GitHub で「Merge pull request」を押す
6. mainへ統合完了

---

## Claude の動作ルール（CLAUDE.md に記載する内容）

```markdown
## Git管理ルール

### ブランチ戦略
- main ブランチには直接commitしない
- 新機能 → feature/機能名 ブランチを作成
- バグ修正 → fix/内容 ブランチを作成

### commitのタイミング
- 機能が動作確認できたらcommitする
- 中途半端な状態ではcommitしない

### commitメッセージ形式
- feat: 〇〇を追加
- fix: 〇〇を修正
- docs: ドキュメントを更新
- chore: 設定・環境変更

### 機能完成後の流れ
1. commitして GitHub にpush
2. gh コマンドでPRを作成（日本語で説明文を書く）
3. ユーザーに「PRを確認してください → GitHubのURLはここです」と伝える

### git操作後に必ずやること
- 現在のブランチ名を日本語で伝える
- VS Code Git Graph で確認するよう促す
- 何をしたか（branch作成/commit/push/PR作成）を一言で説明する
```

---

## 初回セットアップ手順

1. **VS Code Git Graph 拡張をインストール**（拡張機能タブで "Git Graph" を検索）
2. **`git init`** でローカルリポジトリを初期化
3. **`CLAUDE.md`** をプロジェクトルートに作成
4. **`gh repo create`** でGitHubリポジトリを作成・接続
5. **Initial commitをpush** して完了

---

## ユーザーの操作範囲

| やること | 操作 |
|---|---|
| 機能の要望を出す | Claudeに日本語で伝える |
| ブランチ図を確認する | VS Code Git Graph を眺める |
| PRを承認する | GitHubで「Merge pull request」を押す |
| **gitコマンドを覚える** | **不要** |

---

## 将来の拡張（スコープ外）

- 複数人開発（コードレビュー対応）
- CI/CDとの連携
- グローバルCLAUDE.mdへの移行（全プロジェクト共通化）
