---
Ticket: T-EXAMPLE-FEATURE
Checkpoint: C2
Title: コア実装とユニットテスト
Status: Backlog
Owner: coder:TBD
Module: src/example/core.py
PublicAPI:
  - ExampleCore.run
Updated: YYYY-MM-DDThh:mm:ssZ
Tests:
  - pytest tests/example/test_core.py
  - pytest tests/example/test_edge_cases.py
---

## Goal
- 設計された API を実装し、主要なユースケースとエッジケースをカバーする単体テストを追加する。

## Implementation Notes
- `ExampleCore.run` は入力バリデーションを行い、無効な値には例外を投げること。
- 副作用（ログ・外部サービス呼び出し）がある場合はインターフェースを明示し、モック可能にする。
- 変更があれば `spec/overview/directory-structure.md` や関連ドキュメントを更新。

## Testing
- 上記テストコマンドを実行し、結果を `state/reports/T-EXAMPLE-FEATURE.md` の `Test Results` に記録。
- カバレッジやレースコンディションなど懸念があれば `Risks` に追記。

## Exit Criteria
- すべてのテストがパスし、実装がコードレビューに提出できる状態。
- `state/trace/T-EXAMPLE-FEATURE/` に実行ログが残っている。
