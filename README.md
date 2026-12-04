# カスタムコネクター集

星野の Muse 環境で独自に構築したカスタムコネクターのうち、Muse 標準コネクター全208件の一覧（2026-11-29、おじぎねこ氏 @ojigineko_tips のポストの文字起こしで確認）に載っていないものを集めたもの。

## 一覧にないカスタムコネクター（このフォルダーの対象）
- custom.gemini — Gemini API（公式 Gemini API CLI 経由）
- custom.grok — Grok（xAI）API、X 検索
- custom.x-monitor — X.com 監視（X Developer API、読み取り専用）
- custom.youtube — YouTube Data API v3
- custom.firebase-auth — Firebase Authentication（独立モジュールとして設計）
- custom.gbp — Googleビジネスプロフィール API（2026-12-02承認済み。接続は再検証中で、当面の運用は管理画面手順）（2026-12-05 追加）
- custom.tokenlab — AMD TokenLab API（アカウント有効化は未完了）（2026-12-05 追加）
- custom.x_thread — X（Twitter）の投稿・スレッド・記事の読み取り（ブラウザ不要、読み取り専用。通常モードのみ）（2026-12-05 追加）

各コネクターの CONNECTOR.md と connector.yaml を connectors/ に収めた。ヘルパースクリプト（bin/）は当面ローカルに置き、リポジトリ登録の段階で扱いを決める。

## 含めないもの
- 認証情報そのもの（API キー等）は、絶対に含めない。認証情報はサービスごとに分けたグループで、セキュアな情報ボックス側にだけ置く（設計方針：認証情報グループ管理）。
- custom.github-write は、この集まりには含めていない（2026-11-29 時点で文書が雛形のままのため）。

## 状態
- 2026-11-29、GitHub リポジトリ kzsanpei-a11y/custom-connectors に登録した。ファイルの登録は、接続済みの GitHub コネクター経由で行った（custom.github-write のトークン登録は経由していない）。
- 登録時は非公開（Private）で、収録内容を1件ずつ確認したうえでのオーナーの許可を経て、2026-11-29 に公開（Public）に切り替えた。
