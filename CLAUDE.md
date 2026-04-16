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
