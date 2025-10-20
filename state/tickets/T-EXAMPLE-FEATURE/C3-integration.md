---
Ticket: T-EXAMPLE-FEATURE
Checkpoint: C3
Title: 統合テストとドキュメント更新
Status: Backlog
Owner: coder:TBD
Module: tools/example_cli.py
Updated: YYYY-MM-DDThh:mm:ssZ
Tests:
  - pytest tests/example/test_integration.py
  - docs build / linters など必要に応じて追加
---

## Goal
- C1/C2 で定義した機能を統合し、CLI やサービス経由で期待通り動作することを確認する。

## Tasks
1. CLI やジョブのエントリポイントを実装/更新し、設定ファイル (`configs/example.yaml`) を整備。
2. 再現手順を `docs/` に追加し、`CODEX.md` やロールドキュメントに必要な変更があれば反映。
3. 統合テストやスモークテストを実行し、ログを `state/trace/` に記録。

## Exit Criteria
- 統合テストがパスし、`state/reports/T-EXAMPLE-FEATURE.md` に成果とテスト結果が記録されている。
- planner / judge に引き渡せる状態で PR が準備されている。
