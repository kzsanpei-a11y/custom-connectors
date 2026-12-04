> 【統括側での位置づけ訂正：2026-12-05】本文冒頭の「受け皿・未登録・API承認前」という位置づけは現状とずれている。GBP APIは2026-12-02に承認済み（プロジェクト tsudoi-gbp-api）。ただし接続登録は未完了で可否は再検証中であり、当面の運用の正本は管理画面手順（スキル gbp-management）である。本文の設計部分は将来の接続再検証の材料として残す。

# Google Business Profile

**受け皿（スキャフォールド）・未登録・API承認前。** `custom.gbp` は、Google公式のGBP APIでお店のGoogleビジネスプロフィール（「マッサージ＆絵画教室ほしの」、千葉県野田市中野台170-2、掲載先の管理アカウントは tudoijp.s1@gmail.com）を管理するためのカスタムコネクターの受け皿である。2026-11-26時点では、GBP APIの申請が却下され再申請の準備中で、**承認されていないため実接続はできない**。この文書は、承認後にすぐ読み取り確認へ進めるための設計と文書だけを用意したものである。

## 目的

- 有償のGBP管理アプリ（単一拠点で月額1,500円、2026-11-25に本人が料金画面を確認）を使わず、同等の機能をClaudeとGoogle公式のGBP APIで実現する。
- フルサポートの範囲（2026-11-26に本人が決定）：(1) 基本情報の確認・編集・更新、(2) 月ごとの翌月の営業日・休業日の確認と変更、(3) 口コミ（コメント）の管理。
- 照合の正本は、APIで取得した現在値と本人の決定である。AIの生成文は下書きの位置づけにとどめる。

## Connect（承認後に行う）

- 接続は `credentials.request_api_access` で登録する。登録はセキュアな登録フロー（登録リンク／入力カード）を通じて星野本人に入力してもらう。値はチャット・ファイル・スキル・ログに書かない。
- 申請アカウントは tudoijp.s1@gmail.com で確定（2026-11-26の本人の説明）。申請フォームのウェブサイトURLは `https://www.massage-hoshino.com/` で一字一句固定（プロフィール公開表示どおり。却下メールの個別基準によるもので、公式の前提条件ページには「完全一致」の文言はない）。
- 登録の詳細（案。実装フェーズで公式のDiscoveryドキュメントと照合して確定する）：

```json
{
  "provider": "gbp",
  "auth_scheme": "oauth2",
  "scopes": ["https://www.googleapis.com/auth/business.manage"],
  "api_hosts": [
    "mybusinessbusinessinformation.googleapis.com",
    "mybusinessaccountmanagement.googleapis.com",
    "mybusinessnotifications.googleapis.com",
    "mybusinessplaceactions.googleapis.com",
    "mybusinessverifications.googleapis.com",
    "mybusinesslodging.googleapis.com",
    "mybusiness.googleapis.com",
    "businessprofileperformance.googleapis.com"
  ]
}
```

- OAuthスコープは `https://www.googleapis.com/auth/business.manage` を基本とする（公式の基本セットアップページで明示されている単一のスコープ）。読み取りと書き込みで権限を分ける必要があるかは、実装段階で検討する（当初は単一の接続で始め、書き込みは確認の作法で制御する）。
- 承認の確認は、Cloud ConsoleでGBP APIのクォータが300 QPMになっていることで分かる（未承認は0 QPM）。審査は公式FAQによれば14日以内。
- **この文書のapi_hosts一覧は未検証。** 公式のDiscoveryドキュメントでホスト名を一つずつ確認してから登録に使うこと。ホストの追加・変更は、登録の組み立てを確認してから行う。2026-11-26に公式リファレンスで8ホストの実在を確認済み（登録時に再確認）。

## 呼び出しの進め方（フェーズ2→3）

- **フェーズ2＝読み取り専用から始める。** プロフィール、通常営業時間・特別営業時間、口コミ一覧、インサイト相当の取得を実装し、実データで検証する。最初の接続確認は無害な読み取り（プロフィール取得）で行う。
- **フェーズ3＝書き込みは確認の作法つきで。** 特別営業時間、通常営業時間の変更、投稿、口コミ返信の順に、内容を言い直して本人の確認を取ってから実行する。自動投稿・自動返信はしない。下書きまでがClaudeの仕事で、決定は本人が行う。
- 運用は無料の範囲を基本とし、承認後のクォータ（300 QPM）の範囲で使う。

## API構成（2026-11-26の公式情報による。実装時に再確認する）

| API | 役割 |
|---|---|
| My Business Business Information API（v1系） | プロフィール情報（店舗情報、属性、カテゴリ）の取得・作成・更新・削除。営業時間・特別営業時間はこのAPIが扱うロケーション情報の一部とされるが、フィールド単位の公式リファレンス精査は未実施 |
| My Business Account Management API（v1系） | アカウントとアクセス権の管理 |
| Google My Business API 4.9（レガシーv4） | 口コミ（取得・返信）、LocalPosts（投稿）、Media（写真・動画） |
| Business Profile Performance API | インサイト相当（表示回数、経路リクエスト、通話クリック、ウェブサイトクリック等） |
| その他（Lodging、Place Actions、Notifications、Verifications） | 当店では基本的に使わない。必要に応じて有効化する |

- Q&A APIは2025-11-03に廃止され、代替なし。Q&Aへの対応はAPIでは不可能で、管理画面での手作業対応になる。

## 未確認点（承認後に実地で確かめる）

- **口コミ（Reviews）APIは、Basic API Accessの承認だけでは使えない可能性がある。** コミュニティ側の運用記録（複数）では、承認済みプロジェクトでもv4の口コミ呼び出しが403（SERVICE_DISABLED）になり、追加の許可（allowlist）が要るという報告がある。公式ページにはこの追加ゲートの明記は見当たらず、**事実としては未確認**。フェーズ2・3の口コミ取得・返信は、この点が承認後に実地で確認できるまで「できる前提」にしないこと。
- 300 QPMがAPIごとかどうかの公式内訳、営業時間・特別営業時間のフィールド単位のリファレンス精査は未実施。
- 公式の基本セットアップで列挙される有効化対象API（7つ）と、FAQ側の列挙（Performance APIを含む）で粒度が異なる。基本セットアップの列挙は7つ、FAQの列挙はPerformance APIを含め8項目。Googleの公式ページ自体が数で食い違っている。実装時はPerformance APIも有効化対象に含めること。

## Credentials

- 登録済みの接続が認証情報を保持する。実行時は代理値（サロゲート）の形で取得し、その呼び出しの中だけで本物の値に置き換わる方式にする。キーそのものをスキルやプログラムに直接渡さない。
- クライアントID・クライアント秘密・トークンをこの文書、ヘルパー、コマンド引数、環境変数、ログに書かない。星野にもチャットで貼らせない。
- 401／403が出たら、まず依頼の組み立て（登録内容、ホストの登録範囲、渡し方、スコープ）を確認する。それでも駄目なときだけ再接続の登録フローをやり直す。
- 登録ページがクラウドブラウザのポリシーで開けないことがある。その場合は登録リンクを星野に渡し、本人の端末で入力してもらう。

## 変更履歴

- 2026-11-26：受け皿を作成（connector.yaml、CONNECTOR.md）。設計メモ（2026-11-25、もち作成）と、公式・GitHub参考資料（2026-11-26、検品合格）に基づく。登録・実接続は未実施（API承認待ち）。

## Related skills

- [GBP管理スキル（下書き）](~/workspace/custom-skills/gbp-management/SKILL.md)

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
