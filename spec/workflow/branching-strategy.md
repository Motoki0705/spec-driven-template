# Branching Strategy テンプレート

## 目的
- マルチエージェント開発における Git 運用を標準化し、`state/` に記録された進捗と常に同期させる。
- planner がブランチと PR のライフサイクルを統制し、受入基準を満たした成果のみを `main` に取り込む。

## ブランチ階層
- `main`: 常にデプロイ可能な状態を保つ安定ブランチ。
- `release/<version>`: リリース凍結や緊急修正が必要な場合に使用（任意）。
- `feature/<ticket-id>-<slug>`: チケット単位の作業ブランチ。必ず `ticket-id` と対応させる。
- `hotfix/<issue>`: 重大障害時に planner 主導で作成。

## 標準フロー
1. **Kickoff** (`Backlog → Ready`)
   - planner が依存関係を確認し、チケットを `Ready` へ遷移。
   - ブランチ命名を `state/tickets/<ticket-id>/index.md` に追記し、必要であれば先行作成。
2. **Development** (`Ready → In Progress`)
   - coder が feature ブランチをチェックアウトし、実装・テストを進める。
   - 主要コマンドや検証結果を `state/trace/<ticket-id>/` に記録。
3. **Review Preparation**
   - coder が受入基準を満たしたら `state/reports/<ticket-id>.md` を更新し、planner にレビュー準備完了を伝える。
4. **PR Creation** (`In Progress → In Review`)
   - coder が PR を作成し、チケット・テスト結果・ドキュメント更新のリンクを明示。
   - planner が説明を確認し、judge をアサイン。`state/state.json` を `In Review` へ更新。
5. **Review & Iterate**
   - judge がレビューし、指摘は coder が対応。追加テストや修正は `trace` / `reports` に追記。
6. **Merge** (`In Review → Done`)
   - judge 承認後、planner が `main` へマージ。必要に応じてタグ付けやリリースノートを更新。
   - feature ブランチを削除し、`state/state.json` と `state/tickets/` の履歴を更新。
7. **Post-Merge**
   - 残タスクやフォローアップは新規チケットとして planner が管理。

## ブランチ作成チェックリスト
- `git status` がクリーンであることを確認。
- 基底ブランチが最新か確認（例: `git fetch origin && git rebase origin/main`）。
- ブランチ作成後に `git diff --stat origin/main...HEAD` を確認し、想定外の差分がないかセルフレビュー。
- 問題が発生した場合は `state/trace/<ticket-id>/` に状況と対処を書き残す。

## PR テンプレート例
- Linked Ticket(s): `T-XXXX`
- Summary: 主要な変更点と意図
- Test Evidence: `pytest ...` などの結果
- Checklist:
  - [ ] 受入基準を満たす
  - [ ] `state/reports/<ticket-id>.md` 更新済み
  - [ ] ドキュメント更新済み

## GitHub / MCP 運用ノート
- Codex CLI から MCP GitHub サーバーを利用する場合は PAT を設定し、`github__create_branch`, `github__create_pull_request` などのツールを活用する。
- ネットワークや認証エラーが発生した場合は、エラーログを `state/trace/` に残し、planner へ共有。
- push / PR 作成後はリンクをチケットとレポートに記載し、再現性を確保する。

## トラブル防止メモ
- ブランチを別ブランチから切ってしまう事故を防ぐため、作成前に `git branch --show-current` が `main` であることをチェック。
- CI が失敗した場合は原因を `state/reports/` に記載し、修正後に再実行。
- 重大障害やロールバックが必要になった場合は planner が `hotfix` フローを開始し、合意済み手順に従う。

## 権限ポリシー
- マージ権限は planner（または委任された approver）が持つ。
- `force push` は原則禁止。必要な場合は planner の承認と記録を伴う。
- ブランチ削除やタグ作成は planner が責任を持って実行し、`state/trace/` に記録する。
