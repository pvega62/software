---
id: bludhaven-scalar-preview
title: Interactive API reference
slug: /platform-api/reference
sidebar_label: 'Interactive API reference'
sidebar_position: 1
hide_table_of_contents: true
description: 'Explore and test the Blüdhaven Pets OpenAPI 3.1 contract in the Scalar three-pane reference.'
---

import ScalarConsole, { ScalarStandaloneLink } from '@site/src/components/ScalarConsole';

The Blüdhaven Pets platform publishes an OpenAPI 3.1 contract. It covers animal intake, municipal licensing, veterinary clearances, adoption holds, and store inventory. Send calls from the console below. Open the <ScalarStandaloneLink>standalone reference</ScalarStandaloneLink> for a full-window view.

<ScalarConsole />

## Picking a server

Scalar labels each server by its address. The picker shows three URLs.

The first entry is `https://sandbox.bludhaven-pets.workers.dev`. It leads the list and answers over real HTTP. Public routes accept anonymous calls. Secured routes require a credential from the sandbox authorization server.

The second entry ends in `/software/api-mock` and runs the browser demo. Requests resolve inside the page without a credential. The page loads the demo's response table on first visit. Expect the published example records, not live state. The demo also ignores query parameters such as `limit`.

The third entry is `https://api.bludhavenpets.com/v1`. It targets the production gateway, which requires contracted credentials.

The sidebar includes an **Open API Client** button. It passes the contract to Scalar's client app. That app fetches the specification file itself. The import works on the deployed site. A preview on localhost or a local network address can't reach that file.

## Where to go next

- [Test requests](./test-requests.md) - send calls from this console, then validate the contract locally.
- [Authentication and scopes](./authentication.md) - the PKCE exchange, API keys, and the scope catalog.
- [Troubleshooting](./troubleshooting.md) - symptom, status, cause, and fix.
