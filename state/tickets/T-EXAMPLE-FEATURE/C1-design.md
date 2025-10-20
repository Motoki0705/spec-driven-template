---
Ticket: T-EXAMPLE-FEATURE
Checkpoint: C1
Title: 設計と契約の整備
Status: Backlog  # Backlog / Ready / In Progress / In Review / Done
Owner: planner:TBD
Module: docs/design/example.md
Updated: YYYY-MM-DDThh:mm:ssZ
Tests:
  - n/a (設計レビュー)
---

## Goal
- 実装前に設計と契約を整理し、依存関係とリスクを洗い出す。

## Deliverables
- API 契約・データフローを記した設計ドキュメント。
- `spec/tasks/implementation-tasks.md` および `state/state.json` の最新化。

## Tasks
1. 影響範囲の把握と関係者レビューを実施。
2. 設計ドキュメントを `docs/design/` に追加し、リンクを `Links` セクションへ追記。
3. チェックポイント `C2`, `C3` の詳細要件とテストケースを明確化。

## Exit Criteria
- レビューコメントが解消され、planner が `Status=Ready` に更新できる状態。
- リスクとフォローアップが `Notes` に記録されている。

## Trace
- 作業ログを `state/trace/T-EXAMPLE-FEATURE/` に追加すること。
