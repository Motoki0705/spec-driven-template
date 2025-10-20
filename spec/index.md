# Spec Overview & Index

## Template Intent
- `overview/requirements.md` をプロジェクト要件の単一ソースとし、変更はすべてチケット経由で反映する。
- ロール間のハンドオフを円滑にするため、`workflow/` と `roles/` に運用ルールとプレイブックを集約する。
- `state/` に記録された進捗と仕様が常に同期するよう、参照すべきファイルを明示する。

## Directory Guide

### overview/ — プロジェクト全体像
- [requirements.md](overview/requirements.md): ビジネス/プロダクト要件のテンプレートと更新フロー。
- [architecture.md](overview/architecture.md): システム構成と主要コンポーネントの記述テンプレート。
- [data-structure.md](overview/data-structure.md): ドメインデータ・I/O スキーマを整理するための雛形。
- [directory-structure.md](overview/directory-structure.md): リポジトリ構成と役割を記録するフォーマット。

### workflow/ — 流れとルール
- [agents.md](workflow/agents.md): ロール責務・状態遷移・エスカレーション手順。
- [state-formats.md](workflow/state-formats.md): `state/` 配下（tickets, state.json, trace, reports）の構造と更新規約。
- [branching-strategy.md](workflow/branching-strategy.md): ブランチ命名、PR 手順、レビューの必須チェックリスト。

### roles/ — エージェント別プレイブック
- [agent-planner.md](roles/agent-planner.md): 企画・調整ロールのワークフロー。
- [agent-coder.md](roles/agent-coder.md): 実装ロールの標準オペレーションとハンドオフ。
- [agent-judge.md](roles/agent-judge.md): レビュー・検収ロールの判断基準。
- [agent-researcher.md](roles/agent-researcher.md): 調査ロールのタスク受領～成果共有プロセス。

### tasks/ — 実装タスクカタログ
- [implementation-tasks.md](tasks/implementation-tasks.md): フィーチャ要求をチェックポイント単位へ分解するためのテンプレート。

### resources/ — 参考資料
- プロジェクト固有の論文・仕様書などはここに配置。テンプレートでは空にしておき、必要に応じて `README.md` を追加する。

## Reading Guide
- **新規メンバー**: `overview/requirements.md` → `workflow/agents.md` → 担当ロールのプレイブックの順で把握。
- **planner**: `workflow/state-formats.md` と `workflow/branching-strategy.md` を常に参照しながら `state/` を更新。
- **coder / judge**: 着手前に `state/tickets/<ticket-id>/` の `index.md` と各 `C*-*.md` を確認。
- **researcher**: 調査依頼時に `roles/agent-researcher.md` を参照し、成果を `docs/` や `state/reports/` に整理。
