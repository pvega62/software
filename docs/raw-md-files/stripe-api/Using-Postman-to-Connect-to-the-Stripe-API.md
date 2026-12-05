---
id: using-postman
title: Using Postman to Connect to the Stripe API
sidebar_label: 'Using Postman to connect to the Stripe API'
sidebar_position: 2
slug: /stripe-api/using-postman
description: 'Use Postman to connect to the Stripe API.'
---

By the end of this page, you have a forked Stripe collection and a Postman environment that authenticates every request with your API key. You send one request to confirm Stripe accepts the key.

Postman sends requests and shows the responses. A shared workspace keeps your team on the same collection.

## Connection prerequisites

Gather these items before you start:

- A [Postman account](https://www.postman.com/).
- A Stripe account with access to the Dashboard.
- Network access to `https://api.stripe.com/`, the base address for Stripe API requests.

## Set up Postman

1.  Download and install the [Postman app](https://www.postman.com/).
2.  Open the Postman app and complete the setup process.

    ![Postman workspace with the search field across the top](./img/postman-homepage.png)

    You'll see the workspace overview with the search field at the top of the window.

3.  Enter **Stripe** in the search field, then select the **Stripe Developers** workspace.

    ![Postman search results listing the Stripe Developers workspace and dated Stripe API collections](./img/stripe-developers-apis-search.png)

    The result shows the workspace **Stripe Developers**. The line beneath reads *Stripe Developers APIs*.

4.  Select the **Collections** icon, then choose the collection with the newest date in its name.
5.  Select **Fork** to add the collection to your own workspace.

    You'll see the forked collection under **Collections** in your workspace.

## Copy an API key

Stripe authenticates every API request with an API key, sent over HTTPS, and reads the key from an `Authorization` header. Basic Auth and bearer tokens both work.

Your account includes keys, so you copy an existing one rather than generate a key. Stripe recommends a restricted API key for new integrations, because it grants only the permissions you choose. A secret key also works, and grants unrestricted access. Restricted keys start with `rk_`, and secret keys start with `sk_`. These steps handle either type.

1.  Open the [Stripe Dashboard](https://dashboard.stripe.com/), then go to **Developers** > **API keys**.
2.  Reveal a secret key, or create a restricted key with the permissions your requests need.
3.  Select the key to copy it to your clipboard.

    :::note
    Never share your API key with other users.
    :::

4.  Return to the Postman app.
5.  Select **Environments**, then select **Add (+)**.
6.  Enter a name in the **Name** field, such as **Stripe API**.
7.  Enter `secret_key` in the **Variable** cell, then paste the copied key into the **Current Value** cell.

    ![Postman environment setup dialog with the secret_key variable and its current value](./img/image.png)

8.  Select **Save**.
9.  Select the **Environment** dropdown menu, then choose **Stripe API**.

    The dropdown now shows **Stripe API**. Postman adds your key to each request.

## Verifying the connection

Send a request that needs your key. The balance endpoint reads account data. A `200` response proves the key works.

1.  Open the forked collection and select a `GET` request, such as `/v1/balance`.
2.  Select **Send**.

    :::tip[Successful response]
    A `200 OK` response returns JSON, which confirms Stripe accepted the key.
    :::

    :::danger[Error response]
    A `401` response means Postman didn't send a valid key. Check that the variable name matches the collection's. Check too that **Current Value** contains the API key, not the publishable key.

    A `403` response means the key lacks permission for that endpoint. Grant the permission in the Dashboard, or switch to a key with broader access.
    :::

## Next steps

- [Retrieve the balance](./balance/obtain-balance.md).
- [Create a refund](./refund/create-refund.md).
