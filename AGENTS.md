# CODEX — Spec-Driven Onboarding Template

## Purpose
- 新しく参加するエージェントが最短で役割を理解し、仕様主導の開発サイクルへ参加できるようにする。
- ロール別の必読ドキュメントと読み進め方を統一し、`spec/`・`state/` を中核とした運用を再利用可能な形で提示する。
- ブランチ運用・`state/` 更新ルールの参照先を 1 つにまとめ、他プロジェクトへ横展開しやすい形にする。

## Quick Start (All Roles)
1. `README.md` で環境構築要件と依存関係を確認。
2. 本 `CODEX.md` を読み、担当ロールのプレイブックを把握。
3. `spec/index.md` でドキュメント全体像と更新ルールを確認。
4. `spec/tasks/implementation-tasks.md` と `state/tickets/<ticket-id>/` を開き、担当範囲のチェックポイントと受入基準を理解。
5. 不明点や仮定は planner に速やかにエスカレーションし、`state/trace/`・`state/reports/` を活用して作業ログを残す。

## Repository Landmarks
| Path | Purpose | First Read |
|------|---------|------------|
| `spec/` | 仕様・役割・運用ルールの一次情報 | `spec/index.md` |
| `state/` | 進行中チケット・レポート・トレースの現状 | `state/state.json`, `state/tickets/<ticket-id>/index.md` |
| `docs/` | 外部仕様や実験手順など補助資料 | 該当チケットから参照 |
| `tools/`, `configs/` | 実行スクリプトや設定ファイル | チケットの `Configs` 指示に従う |

## Role Playbooks
### Planner
1. `spec/roles/agent-planner.md` を読み、日次ルーチンとエスカレーション基準を確認。
2. `spec/workflow/state-formats.md` と `spec/workflow/branching-strategy.md` を把握し、チケット発行・状態遷移・PR 運用を統制。
3. 新規タスクは `spec/tasks/implementation-tasks.md` で優先度と依存関係を整理し、`state/tickets/<ticket-id>/` に詳細なチェックポイントを定義。
4. `state/state.json` を単一ソースとして維持し、変更時に `updated_at` を更新。
5. ブロッカーや仕様変更は `state/reports/` や `docs/` へ展開して関係者に共有。

### Coder
1. `spec/roles/agent-coder.md` で実装サイクルの標準手順を確認。
2. 割り当てチケットの `Checkpoints` を順番に読み、関数・クラス契約とテスト要件を把握。
3. 実装時は `spec/tasks/implementation-tasks.md` に記載された依存/順序を確認しつつ、`state/trace/<ticket-id>/` にコマンドログを記録。
4. テスト結果と成果物は `state/reports/<ticket-id>.md` に反映し、planner にレビュー準備完了を通知。

### Judge
1. `spec/roles/agent-judge.md` のレビュー基準を参照し、PR の合否を判断。
2. 対象チケットの `index.md` と `C*-*.md` を確認し、受入基準・テスト・デグレ要件を整理。
3. `state/trace/` と `state/reports/` を読み、再現性とテスト結果を確認。
4. 問題がある場合は差戻しと改善点を記録し、必要に応じて planner に状態更新を依頼。

### Researcher
1. `spec/roles/agent-researcher.md` を参照し、調査依頼から成果物共有までの流れを把握。
2. 依頼チケットの `Notes` と参照資料を読み、調査スコープと期待成果を明確化。
3. 調査結果は `docs/` や `state/reports/` にまとめ、根拠となるデータや引用元を明示。

## Operational Checklist
- **Communication**: 不明点やブロッカーは 24 時間以内に共有する。
- **Branches**: `spec/workflow/branching-strategy.md` の命名規則と PR 手順に従う。
- **Trace Logging**: 主要コマンド・検証・失敗例は `state/trace/<ticket-id>/` に JSON で追加する。
- **Testing**: 各チェックポイントの `Tests` を実行し、結果を `state/reports/<ticket-id>.md` に記録する。

## Reference Flow (Example)
1. `CODEX.md` → 担当ロール節を読む。
2. `spec/tasks/implementation-tasks.md` で対象機能のチェックポイントを把握。
3. `state/tickets/<ticket-id>/index.md` と各 `C*-*.md` を確認し、契約内容とテストを理解。
4. 実装→テスト→`state/trace/` の更新→`state/reports/` の更新を行い、planner へレビュー準備完了を連絡。

## Questions & Escalation
- プロセスや仕様の改善案は planner へ提案し、合意後に `spec/` と `state/` を更新。
- 本テンプレートへ変更が必要な場合は専用チケットを起票し、`feature/<ticket-id>-codex-update` ブランチで PR を作成。
