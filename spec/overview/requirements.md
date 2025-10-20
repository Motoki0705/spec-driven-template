# プロジェクト要件テンプレート（Single Source of Truth）

DOC-ID: RQ-<Project-Code>
Version: 0.1.0
Owner: planner:TBD
Status: Draft  <!-- Draft | Active | Deprecated -->
Last-Updated: YYYY-MM-DD

> 本書はプロジェクト要件の単一ソースです。更新は必ずチケット経由で行い、変更理由を `state/trace/` に記録してください。

## 1. 目的と範囲（Purpose & Scope）
- **目的**: ここに取り組む課題と最終的な価値を簡潔に記述する。
- **スコープ**: 対象となるシステム/モジュール/ユーザージャーニーを列挙する。
- **非スコープ**: 対象外とする領域を明確化し、期待値のズレを防ぐ。
- **ステークホルダー**: planner / coder / judge / researcher / business など関係者を明記。

## 2. データと実行環境（Data & Environment）
- **データセット**: 例）`data/<dataset-name>/`（Checksum: TBD）— 用途やサイズ、入手方法を記載。
- **依存関係**: 言語・ランタイム・主要ライブラリとバージョン、外部サービスなど。
- **決定性/再現性**: seed 固定、乱数制御、キャッシュなど再現性を確保する方法。
- **設定の正典**: 例）`configs/<project>.yaml` — 重要な設定ファイルの在り処。

## 3. 機能要件（Functional Requirements）
各機能を `FR-XXX` の形式で整理し、以下の観点を記述する。

### FR-XXX: タイトル
- **背景/根拠**: なぜこの機能が必要か、ユーザー・ビジネス価値。
- **入力**: 使われるデータや依存するコンポーネント。
- **処理**: 実装すべきロジックやアルゴリズムの要点。必要なら擬似コードや式を記載。
- **出力/成果物**: 生まれる成果物（ファイル、ログ、API レスポンスなど）。
- **受入基準**: 定量指標・テスト・デモ条件などを列挙。
- **関連リソース**: `state/tickets/<ticket-id>/`, `spec/tasks/implementation-tasks.md`, `docs/` などへのリンク。

（必要な機能分だけ繰り返し記載する）

## 4. 非機能要件（Non-Functional Requirements）
- パフォーマンス、スケーラビリティ、セキュリティ、アクセシビリティなど必要な観点を箇条書きで整理。
- 運用時の制約（例：SLA、ハードウェア制限）や観測すべきメトリクスも記載。

## 5. マイルストーン & 成功条件
- 主要マイルストーンとターゲット日付。
- 成功判定条件（例：ベータリリース、SLA 達成、顧客検証完了）。
- 依存関係やブロッカーは `state/tickets/` の `Dependencies` と同期させる。

## 6. 変更履歴
| Date | Author | Summary | Ticket |
|------|--------|---------|--------|
| YYYY-MM-DD | planner:TBD | 初版作成 | T-XXXX |

> 履歴の追加は planner が行い、変更点と根拠を簡潔に残す。
