# 支払いウェブフックの処理

> Stripeのウェブフック署名を検証し、迅速に応答し、重複する配送を排除し、重要なイベントに基づいて注文を完了させる。

- **対象読者**：支払いフローを持ち、信頼性の高いフルフィルメントトリガーが必要な開発者。
- **前提条件**：HTTPS経由でアクセス可能なサーバーエンドポイント、およびStripeダッシュボードから取得した署名秘密鍵。
- **目標**：`payment_intent.succeeded`イベントを受け取り、その署名を検証し、注文を正確に1回だけ完了させる。

最終的には、偽造されたペイロードを拒否し、各注文を1回ずつ記録するハンドラーが完成する。なお、署名チェックはすべてのビジネスロジックよりも先に実行される。

オブジェクトの状態が変更されるとStripeはウェブフックを送信します。エンドポイントはイベントを受信し、署名をチェックして処理を行います。ハンドラーはタイムアウト内に応答しなければなりません。なぜなら、Stripeは遅い応答を配送失敗と見なし、再試行するからです。

## 配送パス

Stripeは状態変更後数秒以内にイベントをエンドポイントにプッシュする。ハンドラーは`2xx`ステータスで応答し、その後イベントを処理する。

```mermaid
sequenceDiagram
    autonumber
    participant C as クライアント
    participant S as お客様のサーバー
    participant A as Stripe API
    participant W as Webhook ハンドラー
    C->>S: Submit checkout form
    S->>A: POST /v1/payment_intents
    A-->>S: PaymentIntent and client_secret
    S-->>C: client_secret
    C->>A: Confirm with payment method
    A-->>C: Status requires_action or succeeded
    A->>W: payment_intent.succeeded
    W->>W: Verify signature
    W->>A: 200 OK
    W->>S: Fulfill the order
```

番号付きのステップは順番通りに進む。ステップ7では、クライアントが既に結果を確認した後にイベントが到着するため、クライアントはフルフィルメントトリガーとして機能しない。

## エンドポイントの設定

ダッシュボードの「Developers」 → 「Webhooks」 → 「Add endpoint」でエンドポイントを登録します。Stripeではエンドポイントを作成する際に署名用の秘密鍵（signing secret）が表示されます。この秘密鍵は後ほどダッシュボードでも再確認できます。

| 設定項目 | 値 |
|---|---|
| エンドポイントアドレス | `https://api.example.com/webhooks/stripe` |
| 送信するイベント | `payment_intent.succeeded`, `payment_intent.payment_failed`, `charge.refunded` |
| APIバージョン | ハンドラーを作成した際に対応していたAPIバージョン |

すべてのイベントを受信するハンドラーは、実際にはそのデータを読み取りません。ハンドラーが処理するイベントを選択し、コードが変更された場合は追加してください。

:::note
エンドポイントのバージョンはアカウントのバージョンと異なる場合があります。イベントはエンドポイントに設定されたバージョンに基づいて送信されるため、ペイロードをログする際には`api_version`に記載されているバージョンを確認してください。
:::

## 生のテキストを読む

署名検証にはStripeから送信されたデータの正確なバイト列が必要です。データをオブジェクトにパースすると空白やキーの順序が失われ、その結果署名検証に失敗します。

```javascript title="server.js"
import express from "express";
import Stripe from "stripe";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);
const app = express();

// Keep the raw body for the webhook route only.
app.post(
  "/webhooks/stripe",
  express.raw({ type: "application/json" }),
  handleWebhook
);

// Every other route parses JSON.
app.use(express.json());
```

JSONパーサーを使用する前に、rawパーサーを登録してください。もしくは、JSONパーサーがストリームを先に処理してしまう前にrawパーサーを登録する必要があります。順序を逆にすると、すべてのリクエストでrawデータが空になり、署名の不一致が発生します。

## 署名の検証を行う

Stripeは各配送処理においてエンドポイントの秘密鍵を使用して署名を生成し、その予想される署名と実際の署名を常数時間内で比較します。

```javascript title="server.js"
async function handleWebhook(req, res) {
  const signature = req.headers["stripe-signature"];

  let event;

  try {
    event = stripe.webhooks.constructEvent(
      req.body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET
    );
  } catch (err) {
    console.error("Signature verification failed:", err.message);
    return res.status(400).send(`Webhook error: ${err.message}`);
  }

  res.status(200).json({ received: true });

  await dispatch(event).catch((err) => {
    console.error("Handler failed:", err.message);
  });
}
```

`constructEvent`呼び出しでは署名を再計算し、タイムスタンプの許容範囲を超えたペイロードを拒否します。その後、指定されたイベント情報を返します。これら3つのチェックは、あなたのコードがペイロードにアクセスする前にすべて実行されます。

:::danger
範認されていないペイロードを絶対に信頼してはいけません。署名チェックがなければ、エンドポイントアドレスを知っている誰でも注文を完了扱いにしたり、返金処理をトリガーしたりできます。
:::

## 作業を始める前に必ず応答を返す

Stripeは約20秒間応答を待ちます。注文を処理してメールを送信するハンドラーは、遅い依存関係のために時間切れになることがあります。同じパス内での分析データの更新によりリスクがさらに高まります。その場合、Stripeはイベントを再度実行します。

ハンドラーを2つの段階に分けます：

1. **確認（Acknowledge）**：署名を検証し、`200`を返します。
2. **処理（Process）**：処理が遅いタスクを再試行できるワーカーにイベント情報を渡します。

下記のサンプルでは、応答後に`dispatch`をインラインで呼び出しています。処理に時間がかかる場合は、その呼び出しをキューに移します。

```javascript title="dispatch.js"
async function dispatch(event) {
  switch (event.type) {
    case "payment_intent.succeeded":
      return handleSucceeded(event.data.object);
    case "payment_intent.payment_failed":
      return handlePaymentFailed(event.data.object);
    case "charge.refunded":
      return handleRefunded(event.data.object);
    default:
      return;
  }
}
```

未知のイベントタイプはエラーではありません。Stripeは随時新しいイベントタイプを追加するため、未知のタイプに対応できないハンドラーは本来無視できたはずの配送処理に失敗します。

## 注文は正確に1回だけ処理される

Stripeは失敗した配送処理を再試行し、応答が遅い場合には同じイベントを2回送信することもあります。ハンドラーは重複したデータを正常に処理できなければなりません。

```javascript title="fulfillment.js"
async function handleSucceeded(intent) {
  const already = await hasProcessed(intent.id);
  if (already) return;

  const orderId = intent.metadata.order_id;
  if (!orderId) {
    console.warn("Missing order_id on intent", intent.id);
    return;
  }

  await markOrderPaid(orderId, intent.id);
  await recordProcessed(intent.id);
}
```

イベントIDまたはオブジェクトIDを一意なインデックスに格納し、データベースが二重の書き込みを拒否するようにする。同時に2つのデリバリーが到着した場合、チェック処理と書き込み処理が競合する可能性があるが、一意性制約によりその競合は防がれる。

:::tip
一度限りのイベントについては`event.id`をキーとして使用し、状態変更イベントについては`object.id`をキーとして使用する。返金処理では1回の返金ごとに1つの`charge.refunded`イベントが生成される。料金請求に関してはオブジェクトIDのみが重複する。
:::

## 失敗イベントの処理

支払いに失敗すると`payment_intent.payment_failed`が送信されます。拒否コードを確認し、顧客が支払いを再試行できるかどうかを判断してください。

```javascript title="failures.js"
async function handlePaymentFailed(intent) {
  const error = intent.last_payment_error;
  const code = error?.decline_code ?? error?.code;

  const recoverable = ["insufficient_funds", "processing_error"];
  const canRetry = recoverable.includes(code);

  await recordDecline(intent.metadata.order_id, code, canRetry);

  if (canRetry) {
    await sendRetryEmail(intent.metadata.order_id);
  }
}
```

発行者によってカードがブロックされた場合、自動的に再試行は行いません。再試行を行うとアカウント記録にさらなる拒否情報が追加されるだけです。

## エンドポイントのローカルテスト

Stripeのコマンドラインツールは、本番環境のテストイベントをローカルサーバーに転送するため、デプロイを行わなくても配信状況を監視することができます。

```bash
stripe login
stripe listen --forward-to localhost:4242/webhooks/stripe
```

最初の端末でイベントが表示され、サーバーログにはハンドラーの処理結果が記録される。署名秘密値を誤った値に設定してもエンドポイントは`whsec_`を返すため、署名チェックが実行されていることが確認できる。

```bash
stripe trigger payment_intent.succeeded
```

最初のターミナルにはイベント情報が表示され、サーバーログにはハンドラーの出力が記録されています。シークレット値を間違った値に変更すると、エンドポイントから「`400`」が返されます。これにより、署名チェックが実行されていることが確認できます。

## 配達失敗の診断

| 症状 | 原因 | 修正方法 |
|---|---|---|
| `400` すべてのデリバリーにおいて | 署名チェックに失敗しました。 | エンドポイントのシークレットを使用してください。 | 生のデータ（raw body）は解析しないでください。
| ライブラリのアップグレード後に`400`が発生 | パーサーが検証前にデータの内容を変更してしまった。 | 生のパーサーをJSONパーサーの前に移動させよう。 |
| 1回のデリバリーが繰り返された | ハンドラーがタイムアウトを超えて処理を続けた。 | まずはそのデータを確認し、ワーカーで処理を行おう。 |
| ハンドラーのログに重複したデータが記録されている | レスポンスがタイムアウトを超えたか、再試行が重なった可能性がある。 | 状態変化に関するイベントは`object.id`で、一度限りのイベントは`event.id`でデータを削除しよう。 |
| 全くデリバリーが行われなかった | エンドポイントのアドレスがヘルスチェックに失敗した。 | ダッシュボードからテスト用のイベントを確認し、そのアドレスが`2xx`を返すかを確認しよう。 |

## 古いイベントの再送信

ダッシュボードにはイベントのデータが保存されており、再度送信することが可能です。**開発者** → **Webhook** → 自分のエンドポイント → **イベント** の順に進み、該当するデリバリーを選択して**再送信**を選びます。

再送信により、実際のデータを使ってハンドラーの変更をテストできます。レスポンスコードも必ず確認しましょう。なぜなら、`500`を返す再送信は本番環境でも失敗する可能性があるからです。

## 次のステップ

- これらのインテントを生成するサーバーエンドポイントで[カード支払いを受け付ける](https://pvega62.github.io/software/ja/docs/stripe-api/quickstart/accept-a-payment.md)。
- 外部呼び出し時の再試行ルールについては[非決定性のリクエスト処理](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/idempotency.md)を実施する。
- エンドポイントに割り当てられたバージョンについては[APIのバージョニングとアップグレード](https://pvega62.github.io/software/ja/docs/stripe-api/concepts/versioning.md)を行う。
- 完全なイベントカタログについては[StripeのWebhookドキュメント](https://docs.stripe.com/webhooks)を参照する。
