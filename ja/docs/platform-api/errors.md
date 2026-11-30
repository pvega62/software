# エラーと問題の詳細

> 「RFC 9457で定められた問題の詳細の形式、プラットフォームが発生させる9種類のエラータイプ、およびクライアントがそれらに対処する方法。」

すべての失敗ケースでは`application/problem+json`が返され、その内容はRFC 9457の規格に従っています。この形式では検証エラー、認証エラー、レコードの欠落、およびデータの衝突などが扱われるため、クライアントはそれぞれに対応するパーサーを用意する必要があります。

```json title="409 Conflict"
{
  "type": "https://api.bludhavenpets.com/errors/adoption-hold-conflict",
  "title": "Adoption Hold Conflict",
  "status": 409,
  "detail": "Animal pet_krypto_210 is currently reserved under active hold hld_77a28f expiring at 2026-11-17T08:15:00Z.",
  "instance": "/adoptions/holds",
  "request_id": "req_6c1f90ab3d4e"
}
```

## フィールド

| フィールド | 必須 | 目的 |
|---|---|---|
| `type` | はい | 故障を特定する安定したURIです。この値に基づいてブランチを分けます。 |
| `title` | はい | 故障クラスのための短い人間向けラベル。 |
| `status` | はい | HTTP ステータスコードが本文中にも繰り返し記載されています。 |
| `detail` | はい | 失敗したレコード、フィールド、または制限値を示す一文です。 |
| `instance` | いいえ | 故障を引き起こしたリクエストパス。 |
| `request_id` | いいえ | サポートチケットにおける`X-Request-Id`ヘッダーの値です。 |

`type`でブランチを分岐します。そのURIはリリース間で固定されており、`detail`は人間向けに書かれたプローズです。パターンマッチを行うクライアントは、コピーが変更された最初の時点で処理を中断します。

## エラーカタログ

| `type` | ステータス | |
|---|---|---|
| `/errors/invalid-request` | 400 | パラメータやボディフィールドがスキーマに適合しません。 |
| `/errors/unauthorized` | 401 | リクエストに認証情報がないか、認証情報が期限切れか、キーがレジストリ外にあります。 |
| `/errors/insufficient-scope` | 403 | トークンは認証されましたが、ルートがリクエストするスコープが不足しています。 |
| `/errors/record-not-found` | 404 | その識別子に該当するレコードが見つかりません。 |
| `/errors/microchip-already-registered` | 409 | そのマイクロチップ番号はすでに別の動物に割り当てられています。 |
| `/errors/adoption-hold-conflict` | 409 | その動物は別の申請者が所有しています。 |
| `/errors/duplicate-refund` | 409 | 申請書内のその費用項目についてはすでに返金が行われています。 |
| `/errors/business-rule-rejected` | 422 | リクエストは正常に解析されましたが、ポリシールールにより却下されました。 |
| `/errors/rate-limited` | 429 | 通過した認証情報の有効期間が現在のウィンドウ内で使い切られています。 |

表の幅の都合上、接頭辞`https://api.bludhavenpets.com`は省略されています。完全なURIを構築するには、該当する値の前にこの接頭辞を付けてください。

429エラーはデータの欠陥ではなく、これらのヘッダーによって引き起こされます。[レート制限ガイド](https://pvega62.github.io/software/ja/docs/platform-api/rate-limits.md) covers `Retry-After`認証書ごとの手当額、およびバックオフ（backoff）について。

## 401エラーと403エラーの違い

401エラーはゲートウェイが呼び出し元を認識できなかったことを意味し、403エラーは認識はできたもののトークンの権限が不足していることを意味します。

- **401** は、ヘッダーの欠落、偽造された署名、および `exp` を超えたトークンを対象としています。`WWW-Authenticate` ヘッダーには `error="invalid_token"` が含まれています。
- **403**エラーは有効なトークンが送信されているものの、リクエストのスコープが正しくない場合に発生します。チャレンジ処理では、どのデータをリクエストするかを示す`error="insufficient_scope"`および`scope`パラメータが必要です。

どちらのエラーでも`type`フィールドにエラーの原因が記載されているため、クライアントは`/errors/unauthorized`または`/errors/insufficient-scope`に基づいて対応を行う必要があります。

## 400エラーと422エラーの違い

400エラーはクライアント側の問題を示唆していますが、422エラーはユーザーが確認すべきビジネスルールに関連する問題を示唆しています。

- **400**というエラーコードは、ペイロードが自身のスキーマに違反していることを意味します。必須フィールドが欠落していたり、整数が必要な場所に文字列が入っていたり、値が指定された範囲を超えていたりする場合に発生します。
- **422**というエラーコードは、ペイロードの形式が正しいにもかかわらずプラットフォームが処理を拒否していることを意味します。一般的な原因としては、検疫中の動物、在庫切れの商品、または家庭環境のチェックに不合格となった申請者などが挙げられます。

リクエストを送信したクライアントには400ポイントが、ユーザーが確認する必要があるビジネスルールには422ポイントが与えられます。

```json title="422 Unprocessable Content"
{
  "type": "https://api.bludhavenpets.com/errors/business-rule-rejected",
  "title": "Business Rule Rejected",
  "status": 422,
  "detail": "Animal pet_krypto_210 is under medical quarantine until 2026-11-24 and cannot accept a hold.",
  "instance": "/adoptions/holds",
  "request_id": "req_9a02ce41b8f7"
}
```

## ステータス別の再試行ポリシー

| ステータス | 再試行回数 | 再試行の理由 |
|---|---|---|
| 400 | 無 | 同じエラーが再発した。 |
| 401 | 一度だけ、新しいトークンを使用して | トークンが期限切れになった。 |
| 403 | 指定されたスコープでトークンをリクエストした後 | より広範囲のアクセス権や新たな同意が必要。 |
| 404 | 無 | 指定された識別子に対応するレコードが存在しない。 |
| 409 | 一時的なアクセス制限が解除された後 | アクセス制限は`expires_at`で自動的に解除される。 |
| 422 | ビジネスルールが変更された後 | クォータンタインが解除されたり、在庫が到着したり、カウンセラーが処理を覆したりした場合。 |
| 429 | `Retry-After`秒後 | 再試行のタイム枠が自動的に更新される。 |

`POST`回の再試行には`Idempotency-Key`回のトークン取得が必要。`POST /refunds`回目の再試行では、同じトークンを使用すると元の払い戻しが行われる。

## プロダクション環境での障害のトレース

`X-Request-Id`というエラーコードは成功したレスポンスにも含まれる。そのエラーコードをログに記録し、サポートメッセージにも記載する。サポートスタッフはユーザーに再試行を依頼せずにプラットフォームのトレース情報を確認できる。

顧客が症状を報告すると、トレース可能な識別子によってその報告内容が記録に変換されます。`Animal is stuck as reserved`は、理由が付記されたログの1行となります。

## 関連ガイド

- [認証とスコープ](https://pvega62.github.io/software/ja/docs/platform-api/authentication.md) – 401エラーの背後にある認証ルール
- [レートリミット](https://pvega62.github.io/software/ja/docs/platform-api/rate-limits.md) – 429エラーヘッダーおよび効果的な再試行処理
- [ホールド処理と並行処理](https://pvega62.github.io/software/ja/docs/platform-api/holds-and-concurrency.md) – 2番目のカウンセラーによって引き起こされる409エラー
- [トラブルシューティング](https://pvega62.github.io/software/ja/docs/platform-api/troubleshooting.md) – 修正すべき症状
