# カスタムコネクター集（GitHub リポジトリ準備）

星野の Muse 環境で独自に構築したカスタムコネクターのうち、Muse 標準コネクター全208件の一覧（2026-11-29、おじぎねこ氏 @ojigineko_tips のポストの文字起こしで確認）に載っていないものを集めた、リポジトリ化の準備フォルダー。

## 一覧にないカスタムコネクター（このフォルダーの対象）
- custom.gemini — Gemini API（公式 Gemini API CLI 経由）
- custom.grok — Grok（xAI）API、X 検索
- custom.x-monitor — X.com 監視（X Developer API、読み取り専用）
- custom.youtube — YouTube Data API v3
- custom.firebase-auth — Firebase Authentication（独立モジュールとして設計）

各コネクターの CONNECTOR.md と connector.yaml を connectors/ に収めた。ヘルパースクリプト（bin/）は当面ローカルに置き、リポジトリ登録の段階で扱いを決める。

## 含めないもの
- 認証情報そのもの（API キー等）は、絶対に含めない。認証情報はサービスごとに分けたグループで、セキュアな情報ボックス側にだけ置く（設計方針：認証情報グループ管理）。
- custom.github-write は、トークン登録が未了のため、まだ対象に入れていない。

## 状態
- 準備フォルダーまで。GitHub への登録・公開は未実施。
- GitHub への書き込みには custom.github-write のトークン登録が必要で、その登録は星野本人の操作待ち（既知の詰まり）。
- 公開範囲は未決定。
