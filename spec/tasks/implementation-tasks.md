# Implementation Tasks Template

## Legend
- `[ ]` 未着手
- `[~]` 進行中（PR open / 作業一部完了）
- `[x]` 完了（main 反映）

## How to Use
- フィーチャや改善を `P0` (準備) / `P1` (必須) / `P2+` (後回し可) などの優先度でまとめる。
- 各エントリは `FR-ID — タイトル` の形式で見出し化し、チェックポイント `C1`, `C2`, ... をリストする。
- 各チェックポイントは **実装対象** と **テスト要件** を 1 行または箇条書きで明記し、`state/tickets/<ticket-id>/C*-*.md` に詳細を書く。
- チケットの `status` や担当は `state/tickets/` と `state/state.json` を正として管理する。

## P0: Example — Planning & Alignment
- [ ] C1 要件レビュー  
      実装: ステークホルダーと `overview/requirements.md` のドラフトを確定。  
      テスト: planner / business 承認の記録を `state/reports/<ticket-id>.md` に追加。
- [ ] C2 リスクと依存調査  
      実装: 主要リスク・依存を洗い出し `state/tickets/<ticket-id>/index.md` の `Notes` に記録。  
      テスト: ブロッカー解消策とフォローアップチケットを列挙。

## P1: Example — Feature Alpha
- [ ] C1 コアモジュール実装  
      実装: `src/alpha/core.py` に主要 API を追加し、契約を docstring / type hint で明示。  
      テスト: `tests/alpha/test_core.py` で正常系と代表的エッジケースを網羅。
- [ ] C2 スケジューラ統合  
      実装: `configs/alpha.yaml` に設定を追加し、`spec/overview/directory-structure.md` へ反映。  
      テスト: `pytest tests/alpha/test_scheduler.py`.
- [ ] C3 監視とログ  
      実装: 主要メトリクスをロギングし、再開時に継続する仕組みを追加。  
      テスト: `tests/alpha/test_resume.py`.

## P2: Example — Observability & Tooling
- [ ] C1 メトリクス集計スクリプト  
      実装: `tools/metrics.py` を追加し、成果物を `state/reports/<ticket-id>.md` に添付。  
      テスト: `pytest tests/tools/test_metrics.py`.

## Done When
- 優先度 P1 までのチェックポイントがすべて完了し、受入基準を満たす。
- `state/tickets/` の `status` が `Done`、`state/reports/` に成果・テスト結果が記録されている。
- PR がレビュー・マージ済みで、`spec/` と `docs/` の更新が反映されている。
