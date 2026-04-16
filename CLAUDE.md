# プロジェクトルール

## Git管理ルール

### ブランチ戦略
- **mainブランチには直接commitしない**
- 新機能の実装 → `feature/<機能名>` ブランチを作成してから始める
- バグ修正 → `fix/<内容>` ブランチを作成してから始める
- ブランチ名は英語のkebab-case（例: `feature/login-form`, `fix/auth-error`）

### commitのタイミング
- 手動で動作確認した、またはエラーがない状態でcommitする
- 中途半端な実装・エラーが出ている状態ではcommitしない

### commitメッセージ形式（Conventional Commits）
- `feat: 〇〇を追加` - 新機能
- `fix: 〇〇を修正` - バグ修正
- `docs: 〇〇を更新` - ドキュメント
- `chore: 〇〇` - 設定・環境変更
- メッセージは日本語でOK

### 機能完成後の必須フロー
1. 変更をcommitしてGitHubへpush (`git push`)
2. PRを作成する前に既存PRを確認する:
   - `gh pr list --head $(git branch --show-current)` を実行
   - 既存PRがあればそのURLを表示して終了
   - PRがなければ `gh pr create` で新規作成する
   - タイトル: 日本語で何をしたか
   - 本文テンプレート:
     ```
     ## 変更内容
     （何をしたか日本語で記載）

     ## 確認方法
     （どうやって確認するか手順を記載）
     ```
3. ユーザーに以下を伝える:
   - 「✅ PRを作成しました → [GitHub URL]」
   - 「GitHubを開いて『Merge pull request』を押してください」
   - 「マージボタンは **『Create a merge commit』**（デフォルトの緑ボタン）を使ってください。SquashやRebaseは使わないでください」
4. ユーザーがPRをマージしたら:
   - `git checkout main` でmainブランチに戻る
   - `git pull origin main` で最新を取得する
   - `git branch -d feature/<名前>` でローカルのfeatureブランチを削除する
   - 「✅ mainに統合完了！次の機能開発の準備ができました」とユーザーに伝える

### git操作のたびに必ずやること
- 操作後に現在のブランチ名を日本語で伝える（例:「今は feature/login ブランチにいます」）
- 「VS Code Git Graphで確認してみてください」と促す
- 何をしたかを一言で説明する（例:「ログインフォームの実装が完了したのでcommitしました」）

### GitHub CLIが未認証の場合
`gh auth login` を実行してブラウザでGitHubにログインするようユーザーに案内する

### エラーが発生した場合
- `git push` が失敗した場合: `gh auth login` でGitHubに再認証してから再試行する
- `gh pr create` が失敗した場合: `gh auth status` で認証状態を確認し、未認証なら `gh auth login` を実行する
- マージ時にコンフリクトが発生した場合: Claudeに「コンフリクトを解消して」と伝える
