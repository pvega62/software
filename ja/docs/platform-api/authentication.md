# 認証とスコープ

> 『同意画面に同意するか、curlを使用してトークンを生成し、署名されたOAuth 2.0トークンを持ってセキュアなルートを呼び出します。10種類のスコープと401エラーと403エラーの違いについても解説しています。』

2種類の認証情報がセキュアなルートに到達します。どちらを使用するかはコードの実行場所によります。

| 認証情報 | 伝送方法 | 使用者 | 有効期限 |
|---|---|---|---|
| ベアラートークン | `Authorization: Bearer <token>` | スタッフポータルおよびパートナーレスキューの統合機能 | 有効期限は1時間で、更新トークンの有効期間は30日間 |
| APIキー | `X-API-Key: <key>` | サーバージョブおよびPOSレジ端末 | 管理者がキーを交換するまで有効 |

両方の認証情報はサンドボックスゲートウェイで使用可能であり、各セキュリティ設定されたルートは受け入れた認証情報のいずれかを検証します。これらは代替手段であり、特定の順序ではありません。小売ルートで`X-API-Key`を送信すると、トークンなしで呼び出しが正常に処理されます。

5つのルートはすべてのユーザーに開放されています。`GET /animals`、`GET /animals/{animalId}`、`POST /applicants`、`POST /sessions`、`POST /webhooks/test-dispatch`にはセキュリティ要件がありません。導入を検討するユーザーはアカウントを取得する前にカタログを閲覧でき、受信側のテストには認証情報は不要です。

## リファレンスからのサインイン

サンドボックスゲートウェイが認証サーバーを実行しているため、「Connect」ボタンを押すと本格的なサインインが完了します。

1. [インタラクティブリファレンス](https://pvega62.github.io/software/ja/docs/platform-api/reference.md) を開いてください。ドロップダウンリストの先頭に **Sandbox gateway** が表示されるので、他のターゲットが表示された場合は、こちらを選択してください。
2. 認証パネルを開き、`bludhaven_oauth` の **接続** ボタンを押してください。
3. 同意画面に移ります。そこにはクライアントがリクエストした権限範囲が表示されており、「Approve（承認）」および「Deny（拒否）」のボタンがあります。
4. コンソールからトークンが返されます。セキュリティで保護されたリクエストを送信し、ゲートウェイが署名、有効期限、および権限範囲を確認します。

同意画面はゲートウェイ上に表示されるため、フローは一時的にそのページを離れます。もしリファレンスが埋め込みコード内で実行され、ポップアップからコードを返すことができない場合は、[スタンドアロンのリファレンス](https://pvega62.github.io/software/scalar-view)を開いてそこでログインしてください。

## オーソリゼーションコードフロー

ゲートウェイは両方のエンドポイントを公開しており、契約書ではこれらが`bludhaven_oauth`の下で定義されています。

1. クライアントは検証器を生成し、その検証器のSHA-256ハッシュ値を含む`code_challenge`を`https://sandbox.bludhaven-pets.workers.dev/oauth/authorize`に送信します。
2. 担当者は、同意画面で申請された範囲を承認します。
3. ゲートウェイは、有効期間が2分間の認可コードとともにクライアントへリダイレクトします。
4. クライアントはコードと元の検証器を`https://sandbox.bludhaven-pets.workers.dev/oauth/token`に投稿します。
5. レスポンスには`access_token`、`token_type`、`expires_in`、付与された`scope`、および`refresh_token`が含まれます。

PKCE が重要となるのは、パートナー連携が誰も管理できないデバイス上で動作するためです。傍受されたコードは、検証器がなければ役に立ちません。

クライアントIDは`bludhaven-staff-portal`です。パブリックデモでは秘密を保持することができないため、このクライアントはPKCEのみを使用して認証を行い、漏洩する秘密は存在しません。

## curl を使用してトークンを発行する

スクリプトには同意画面を承認するためのブラウザがなく、クライアントの認証情報により1回のPOSTでトークンが生成されます。

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=bludhaven-staff-portal" \
  -d "scope=read:animals write:animals"
```

```json title="200 OK"
{
  "access_token": "blud_at_eyJzdWIiOiJjbHVk...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "read:animals write:animals"
}
```

`scope`を省略するとゲートウェイは4つの読み取り権限を付与します。カタログ外の権限をリクエストすると、呼び出しは`400`と`invalid_scope`を返します。

以降のすべての呼び出しではヘッダー内でトークンを再利用します。

```bash
curl https://sandbox.bludhaven-pets.workers.dev/animals/pet_krypto_210/health-records \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

そのルートでは`read:animals`が必要なため、`write:animals`のみを含むトークンを使用すると`403`が返されます。

## トークンの更新

アクセストトークンが有効期限切れになる前にリフレッシュトークンを送信します。ゲートウェイは新しいトークンペアを返し、古いアクセストトークンは無効になります。

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=refresh_token" \
  -d "refresh_token=<REFRESH_TOKEN>" \
  -d "client_id=bludhaven-staff-portal"
```

クライアントの認証情報にはリフレッシュトークンが含まれておらず、クライアントはいつでも新しいトークンを生成できます。

## APIキーによる認証

レジスターテルミナルや夜間ジョブにはブラウザもセッションもありません。それぞれがキーを持ち、各キーはそのジョブが必要とするルートのみをカバーします。

サンドボックスは2つの有効なキーを公開しています。テスト用の認証情報はコピー可能でなければならないため、これらは公開されています。

| キー | アクセス可能なユーザー | 通常の呼び出し元 |
|---|---|---|
| `bpk_sandbox_pos_7f3a91c4` | `read:retail`, `write:retail` | ポイントオブセールレジスター |
| `bpk_sandbox_ops_2d8be05f` | `read:animals`, `write:animals`, `write:adoptions`, `read:retail` | 毎夜の統合ジョブ |

ヘッダー内にキーを送信し、すべてのトークン処理をスキップする

```bash
curl https://sandbox.bludhaven-pets.workers.dev/retail/inventory \
  -H "X-API-Key: bpk_sandbox_pos_7f3a91c4"
```

このレジスターキーは在庫情報を読み取り、供給注文を行う。同じキーを動物情報の更新に使用するとゲートウェイが拒否する

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/animals \
  -H "X-API-Key: bpk_sandbox_pos_7f3a91c4" \
  -H "Content-Type: application/json" \
  -d '{"name": "Orion", "species": "dog", "microchip_id": "985141002348999", "intake_branch_id": "loc_harbor_04"}'
```

```json title="403 Forbidden"
{
  "type": "https://api.bludhavenpets.com/errors/insufficient-scope",
  "title": "Insufficient Scope",
  "status": 403,
  "detail": "This API key lacks write:animals. Use a key assigned that scope, or send an OAuth token.",
  "instance": "/animals"
}
```

オペレーションキーに置き換えると、同じリクエストでも`201`が返される。キーはカタログ全体ではなく、特定の範囲のデータを管理する：一晩中カウンターに残されたレジスターでは動物情報を削除できない

認識されない値が返されると`401`が返され、エラーメッセージにはトークンではなくシステムの名称が表示される

```http
WWW-Authenticate: ApiKey realm="bludhaven", error="invalid_key"
```

キーのローテーションは3つのステップで行われる：

1. 代替キーを発行する。
2. 新しい値をデプロイする。
3. 最後のユーザーが操作を終えた後に古いキーを削除する。

金曜日の夜にキーがローテーションされると、土曜日にレジスターが正常に動作しなくなる。

## 呼び出しが失敗した場合

ゲートウェイは2種類のエラーを返し、ヘッダーがそれらを区別する。

| ステータス | 意味 | 課題 |
|---|---|---|
| `401` | 認証情報がない、偽造または期限切れのトークン、使用停止中のセッション、またはレジストリ外のキー | `Bearer … error="invalid_token"` または `ApiKey … error="invalid_key"` |
| `403` | 有効な認証情報だが、ルートが必要とするスコープが欠けている | `error="insufficient_scope", scope="write:animals"` |

`403`の内容には`detail`で必要な認証範囲が記載されています。認証時にその範囲をリクエストし、再度試行してください。本番環境でこのエラーが発生したスタッフポータルはサインイン時に必要な認証情報が不足していました。

`401` のボディにはエラーの原因が文章で説明されているため、読者はどの認証情報が必要だったかを把握できる。トークンのみを受け取るルートは`That route takes an OAuth bearer token, not an API key.`でキーを拒否する。

## スコープカタログ

各スコープは1つの処理を許可する。ワークフローに必要な狭い範囲のスコープのみをリクエストする。`admin:adoptions`の状態のパートナートークンは、実際の処理を無効にすることができる。

| スコープ | 許可される処理 |
|---|---|
| `read:animals` | 動物の記録、受け入れ履歴、および引き取り資格の確認 |
| `write:animals` | 動物記録の作成、修正、および削除 |
| `read:adoptions` | 受け入れ申請書の管理 |
| `write:adoptions` | 申請内容の保留、リリースの管理、および申請書の提出 |
| `read:applicants` | カウンセラーのレビュー中の申請者アカウントの管理 |
| `write:applicants` | 申請者アカウントの作成および修正 |
| `vet:clearance` | 獣医師の資格証明書の提出（許可を受けた専門家のみ） |
| `read:retail` | 在庫状況と供給注文の管理 |
| `write:retail` | 供給注文の発行およびキャンセル |
| `admin:adoptions` | 保留処理に関する競合状況の解決および費用の返金 |

## 利用者のセッション

申請者はスコープ（処理内容）を確認することはできない。パブリックポータルではメールアドレスとパスワードを使って一時的なトークンを取得する

```bash
curl -X POST https://sandbox.bludhaven-pets.workers.dev/sessions \
  -H "Content-Type: application/json" \
  -d '{"email": "nadia.okafor@fastmail.com", "password": "<PASSWORD>"}'
```

```json title="200 OK"
{
  "token": "blud_sess_eyJzdWIiOiJ1c3JfOTkyMWJjIn0.9c1f4d2b7a",
  "expires_at": "2027-01-15T21:04:11Z",
  "scope": "read:applicants write:applicants"
}
```

ゲートウェイは毎回新しいトークンを生成するため、必ず自分の応答からそのトークン値をコピーしてください。上記の例はトークンの形式を示しているが、これは実際に使用できる認証情報ではない

ポータルはトークンをメモリ内に保持し、決してストレージに書き込みません。申請者が読むための情報のみを提供するため、盗まれたセッションでは入力データや小売関連の処理に影響を与えることはありません。`DELETE /sessions/current`によってトークンが削除され、その後同じトークンを使用した呼び出しでは`401`が返されます。

## どのターゲットが何を検証するか

| ターゲット | 認証情報のチェック内容 |
|---|---|
| ブラウザデモ | 認証情報なしでもすべてのルートに応答する。 |
| サンドボックスゲートウェイ | トークンの署名、有効期限、スコープのチェック、またはキーのレジストリ照会とスコープの確認。不正な認証情報は`401`を返し、スコープが欠落している場合は`403`を返す。 |
| プロダクション環境 | 同じチェックに加えて、クライアントレジストリの取り消し機能と各キーに対する監査トレイルがある。 |

プロダクション環境ではサンドボックスで実行可能な操作以外に追加される機能はない。なぜならデモ環境にも実際の認証サーバーが含まれているからです。

## プラットフォームがサポートするスキーム

APIには4種類の認証情報が使用できる。契約書ではそのうち3つがセキュリティ方式として定義されており、4番目の方式はトークンタイプとして「ベアラースキーム」を利用する。

| 契約書に記載された認証方式 | その認証方式が識別する対象 | 使用される場面 |
|---|---|---|
| `bludhaven_oauth`（認証コード） | スタッフまたはパートナー向け。同意プロセスが必要 | スタッフ用ポータル、パートナー向けのインテグレーション |
| `bludhaven_oauth`（クライアント認証情報） | 人間の介入なしでサービスを利用する場合 | 毎夜のジョブ処理、レコンサイルスクリプト |
| `api_key` | デバイスやインテグレーション向け。固定されたスコープが設定されている場合 | POS端末、サーバー間の同期処理 |
| `POST /sessions` からのベアラートークン | 1つのブラウザセッション用 | 公開採用ポータル |

OAuthは、ユーザーの認証情報が必要な統合処理をカバーし、キーはデバイス上に保存されている認証情報をカバーする。

### 本番環境での追加機能

プロダクション環境ではさらに2つの機能が利用可能だが、公開デモではこれらを実現できない。

- **スタッフのシングルサインオン。** OpenID Connectを使用してサインイン処理を自治体のIDプロバイダーに委譲し、トークンのやり取りはそのまま維持される。
- **相互TLS。** バックオフィス間の通信ではクライアント証明書が使用されるが、Cloudflareの`workers.dev`ホストではこれを受け付けないため、サンドボックス環境ではこの機能をデモンストレーションできない。

外部のWebhookはHMACのリクエスト署名機能を利用します（`X-Bludhaven-Signature`）。サンドボックスはライブテストのディスパッチを受け付けるエンドポイントを提供しています（[Webhookガイド](https://pvega62.github.io/software/ja/docs/platform-api/webhooks.md)）。

HTTP Basicモードではこの情報は表示されない。各リクエストではBase64エンコードされたデータが平文として送信され、ベアラートークンが同様のサーバー間通信を行う際に使用される（スコープ情報も含まれる）。

## 認証情報のエンドポイント

パートナークライアントIDや割り当てられたAPIキーについては**budbaker@bludhavenpets.com**までご連絡ください。統合処理に必要なスコープ情報や対応するブランチ名もご記載ください。失敗したリクエストから`X-Request-Id`情報も必ず添付してください。
