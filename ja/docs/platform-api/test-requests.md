# リファレンス内でのテストリクエスト

> 「Try Itコンソールがデプロイされたサイト上のリクエストにどのように応答するか、サンドボックスゲートウェイを呼び出す方法、トークンやAPIキーを使用してセキュリティ要件を満たす方法。」

スカラーリファレンスはリアルタイムでリクエストを送信します。**サンドボックスゲートウェイ**がサーバーリストの先頭にあり、そこへ送信されたリクエストは実際のネットワークを経由します。シェルでも同じ呼び出しを実行できます。代わりに**ブラウザデモ**を選択すると、アカウントやローカルプロセスなしで結果がページ内に表示されます。

## ブラウザデモの仕組み

公開されているコントラクトには3つのターゲットが記載されています。そのうちの1つ（`/software/api-mock`）は、ユーザーが現在閲覧しているページに対応します。リファレンスページ内のリクエストハンドラーが、コントラクト自体のスキーマ例から生成されたレスポンスボディを使ってそのパスへのリクエストに応答します。

この設計により3つの問題が一度に解決されます：

- **混合コンテンツブロックは禁止です。** HTTPS を経由して読み込まれたページでは、`http://localhost` を呼び出すことはできません。同じオリジンからのリクエストを避けることで、ブラウザによる拒否を防ぎます。
- 最初のリクエストを送信してください。
- **サーバーを常に稼働させる必要はありません。** GitHub Pagesは静的なファイルを提供するため、静的ホストではモックサーバーを実行することができません。処理内容はユーザーのブラウザ内で実行されます。

:::note[レスポンスはコントラクトから返されます]

各ボディはスキーマの例から生成されています。フィールド名、エンム（enum）、マイクロチップのパターン、およびRFC 9457の形状はすべて仕様に準拠しています。プロダクション環境またはサンドボックス環境を選択すると、実際のホストが対象となります。

:::

## 最初のリクエストを送信してください。

1. [インタラクティブなAPIリファレンス](https://pvega62.github.io/software/ja/docs/platform-api/reference.md) を開いてください。
2. サーバードロップダウンメニューが「Sandbox gateway」と表示されていることを確認してください。このルートには認証情報は不要です。
3. `GET /animals/{animalId}`を展開し、パス値として`pet_krypto_210`を入力した後、「Send」を選択してください。

レスポンスには、マイクロチップの情報（`985141002348123`）、狂犬病予防タグの情報（`RB-2026-9921`）、および`AVAILABLE`のステータスが含まれます。

## 養子縁組カタログやテスト用のWebhookを受け付けるルートは公開されています。養子希望者はアカウントを作成する前にカタログを閲覧でき、受け取り側のテストにも認証情報は不要です。残りのルートではセキュリティ上の要件があります：

養子縁組カタログおよびテスト用Webhookの送信を受け付けるルートは公開されたままです。養子縁組を希望する方はアカウントを作成する前にこのカタログを閲覧でき、受取側のテストには認証情報は不要です。その他のルートにはセキュリティ上の要件が適用されます。

| ルート | 要求 |
|---|---|
| `GET /animals` | 公開カタログ。 |
| `GET /animals/{animalId}` | 公開されている動物のプロフィール。 |
| `POST /applicants` | 登録によりアカウントが作成されます。 |
| `POST /sessions` | ログインするとトークンが生成されます。 |
| `POST /webhooks/test-dispatch` | 受信側のテストには認証情報は不要です。 |
| その他すべての場合 | OAuth 2.0 ベアラートークン、またはキーを受け付けるルートでは `X-API-Key` を使用する。|

**ブラウザデモ**ではこれらの要件が無視されるため、すべてのルートは認証情報なしで応答する。サンドボックスゲートウェイではこれらの要件がチェックされるため、デモでは成功するリクエストがサンドボックスゲートウェイでは失敗することがある。

## リクエストの認証

契約書には実際の認証サーバーが定義されているため、`bludhaven_oauth` のエントリーには貼り付けフィールドではなく **「Connect」** ボタンが表示される。「Connect」を押すと、サンドボックスゲートウェイで同意画面が表示される。

| コンソールからの操作 | 実行するアクション | ヘッダー |
|---|---|---|
| `bludhaven_oauth` | 「Connect」 → 認可 → 送信 | `Authorization: Bearer <token>` |
| `api_key` | `bpk_sandbox_pos_7f3a91c4` を貼り付け | `X-API-Key: <key>` |

「register」キーは小売ルートを処理します。動物に関する情報を取得する場合は、`bpk_sandbox_ops_2d8be05f` を貼り付けてください。[認証ガイド](https://pvega62.github.io/software/ja/docs/platform-api/authentication.md) には、各公開キーがどのような処理を行うかが記載されています。

シェルからの操作ではこのパネルが省略され、ヘッダーが直接送信される。

```bash
curl https://sandbox.bludhaven-pets.workers.dev/retail/inventory \
  -H "X-API-Key: bpk_sandbox_pos_7f3a91c4"
```

ヘッダーを持たないセキュリティ対策が施されたルートでは、`401 Unauthorized` と共に `ProblemDetails` のボディおよび `WWW-Authenticate` のチャレンジが返されます。架空のキーを使用すると同様に失敗します。なぜなら、ゲートウェイはその値を自身のレジストリで照会するからです。

## 実行すべき処理の流れ

### 動物のレコードを読み取る

`GET /animals/pet_krypto_210`を送信します。応答として、ネストされた健康状態の記録および$150の預かり料金を含む`Animal`スキーマが返されます。パス値を`pet_krypto_999`に置き換えても、ハンドラーはルートテンプレートにマッチするため引き続き応答します。

### 矛盾するホールド処理を試みます。

`animal_id` を `pet_krypto_210` に設定し、任意の `applicant_id` を伴って `POST /adoptions/holds` を送信する。最初の呼び出しでは新しいホールド ID、30 分間の `expires_at`、および `seconds_remaining` カウントダウンを含む `201 Created` が返される。同じ `animal_id` で再度送信すると、ハンドラーはあなたの進行をブロックしたホールドを名指す `ProblemDetails` ボディを含む `409 Conflict` を返す。

最初の応答からホールドIDをコピーし、カウントダウン情報を確認するために`GET /adoptions/holds/{holdId}`を、または動物を解放するために`DELETE /adoptions/holds/{holdId}`を送信します。解放するとロックが解除され、次のホールド処理が正常に実行されます。このロックはページセッション中に有効であり、ページを再読み込むとリセットされます。

このフローは、クライアントが`type`、`title`、`detail`をどのように処理するかを示し、失敗ではなく待機リストを提供します。

### 返金を記録します。

`POST /refunds`を送信し、`application_id`を`app_2026_1188`に設定し、`amount_cents`を`10000`に、`reason`を`CANCELLATION_AFTER_48H`に指定します。ハンドラーは預かり料金および必要な用品情報を`breakdown`として返し、差し押さえられた預かり料金やライセンス料金を明記します。調整処理ではこのデータが正確に読み取られます。

### 契約で定義されていない操作を要求します。

`GET /animals/pet_krypto_210/notes`を送信します。該当する操作は存在しないため、ハンドラーは`ProblemDetails`を含む`404`を返します。この応答によりクライアントが必要とするエラーメッセージが表示されます。

## サンドボックスゲートウェイを呼び出します。

**サンドボックスゲートウェイ**は実際のHTTPと同じデータを提供します。ブラウザを使用せずにすべての操作が処理されます。

```bash
curl https://sandbox.bludhaven-pets.workers.dev/animals/pet_krypto_210
```

安全なルートにはこのゲートウェイが署名したトークン、または認識可能なキーが必要です。キーパスにはヘッダーのみが必要で、交換処理は不要です。

```bash
curl https://sandbox.bludhaven-pets.workers.dev/retail/inventory \
  -H "X-API-Key: bpk_sandbox_pos_7f3a91c4"
```

トークンパスは「mint」で始まります。

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=bludhaven-staff-portal" \
  -d "scope=write:animals"
```

レスポンスから`access_token`を次の呼び出しにコピーしてください。

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/animals \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Orion", "species": "dog", "microchip_id": "985141002348999", "intake_branch_id": "loc_harbor_04"}'
```

そのヘッダーを除外すると、同じ呼び出しでは`401`と`ProblemDetails`のボディ、および`WWW-Authenticate`のチャレンジが返されます。どちらかの種類の偽の値を送信すると、ゲートウェイは同じように応答します（署名を検証するかキーを照会するため）。`write:animals`が欠けている本物の認証情報を送信すると、`403`と`insufficient_scope`が含まれた結果が返されます。

[認証ガイド](https://pvega62.github.io/software/ja/docs/platform-api/authentication.md)では、同意画面、2つの公開キー、および10個のスコープについて説明されています。

この機能の動作はコンソールでの動作と同じです。`POST /adoptions/holds`を2回送信し、その後に`animal_id`を送信すると、ライブホールド（live hold）状態を示す`409`が返されます。そのIDをコピーしたら、`GET /adoptions/holds/{holdId}`を使ってカウントダウンを確認するか、`DELETE /adoptions/holds/{holdId}`を使って動物を解放します。

`GET /health`には、ゲートウェイが読み込んだ契約内容、操作回数、ライブホールドの数、OAuthエンドポイント、および公開されたキーの数が記載されています。デプロイ後に実行して、ゲートウェイがネットワークに接続されていることを確認してください。

### 直接ストレージへの事前署名付きアップロードのテスト

署名付きアップロードURLを生成し、アプリケーションAPIを経由せずにバイナリデータをストレージに直接ストリーミングします：

```bash
# 1. Request presigned upload URL (needs write:animals scope)
curl -X POST https://sandbox.bludhaven-pets.workers.dev/animals/pet_krypto_210/photos \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"content_type": "image/jpeg", "caption": "Krypto in harbor yard"}'
```

範囲外の変更が加えられたり期限切れになった署名を送信すると`upload_url`が返されます。正常にアップロードされると、検証済みのSHA-256チェックサムとパブリックCDN URLが含まれた`PUT`が返されます。

```bash
# 2. PUT binary file directly to storage endpoint
curl -X PUT "<UPLOAD_URL>" \
  -H "Content-Type: image/jpeg" \
  --data-binary "@photo.jpg"
```

改ざんされた署名または期限切れの署名では `403` が返される。アップロードに成功すると、検証済みの SHA-256 チェックサムとパブリック CDN URL を含む `200` が返される。

### シミュレーションされたWebhookのディスパッチをテストする

署名済みのWebhookイベントを送信し、ローカルにあるHMAC受信者を検証してください。

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/webhooks/test-dispatch \
  -H "Content-Type: application/json" \
  -o webhook-dispatch.json
```

ゲートウェイは完全なペイロードデータに署名を行い、その応答を`webhook-dispatch.json`に書き込みます。`node scripts/verify-webhook.mjs webhook-dispatch.json`でその内容を確認してください。[Webhookガイド](https://pvega62.github.io/software/ja/docs/platform-api/webhooks.md)ではNode.jsおよびPythonにおける署名方法について説明されています。

参考コンソールでもこの呼び出しは**Webhooks**の項目にリストアップされています。**Browser demo**を使ってこの処理を実行すると、応答ヘッダーで署名が確認できます。なぜならデモ環境ではリクエスト時に署名が行われるからです。

:::warning[保留がリセットされる場合があります]

ゲートウェイは短期間使用されるエッジ環境で動作します。再利用されたエッジ環境では保持状態が失われるため、保持IDは処理完了直後に`404`に返されることがあります。そのため、`404`のデータを「解放済み」として読み取るのではなく、新しい保持処理を実行する必要があります。

:::

## 各ターゲットの機能

| 機能 | Browser demo | Sandbox gateway | Production |
|---|---|---|---|
| 配置済みのサイトで動作するか | はい | はい | はい（認証情報が必要） |
| 契約書の内容に忠実な文書を返す | はい | はい | はい |
| 採用状態マシンの実行を強制する | 保持し、読み取り、解放する | 保持し、読み取り、解放する | Yes |
| 30分間のホールドTTLが適用されます | カウントダウンのみ、リーパーはありません | カウントダウン、リーパーなし、リセット可能 | はい |
| リクエスト間でレコードを保持する | リロードするまでのみ保持 | アイソレートがリセットされるまでのみ保持 | はい |
| 認証情報が必要 | いいえ | はい（セキュリティで保護されたルートでは） | はい |
| トークンの署名とスコープを検証する | いいえ | はい | はい |

ターゲットシステムではリクエストボディをスキーマに基づいて検証していません。契約書（contract）に記述された構造に従って処理が行われ、ゲートウェイ（gateway）がその結果に応じて応答します。

## 関連ガイド

- [インタラクティブAPIリファレンス](https://pvega62.github.io/software/ja/docs/platform-api/reference.md) – これらのリクエストを送信するコンソール。
- [ドメインモデル](https://pvega62.github.io/software/ja/docs/platform-api/domain-model.md) – デモやサンドボックス環境では適用されない状態機械（state machine）。
- [採用と並行処理](https://pvega62.github.io/software/ja/docs/platform-api/holds-and-concurrency.md) – `409`の例の背後にある競合処理規則（conflict rules）。
