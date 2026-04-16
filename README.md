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
