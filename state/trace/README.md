# state/trace テンプレート

- coder / researcher が主要なコマンドログや検証結果を JSON で記録する場所。
- ファイル名は `YYYYMMDDThhmmss-<short-hash>.json` を推奨。
- 各エントリには `commands`, `artifacts`, `environment` などを含め、再現性を担保する。
