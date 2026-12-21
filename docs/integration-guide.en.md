# TelcoAds — Integration Guide

**Version:** 3.1 (Web SDK v3.0.0, de-identified flow via VTNET) · **Updated:** 21 Dec 2026 · [Tiếng Việt](integration-guide.md)

This guide explains how partners integrate TelcoAds into their advertising stack: the Web SDK on websites and the backend API.

From version 3.0, subscribers are identified through the carrier's authentication gateway. TelcoAds issues a `sid` that is a de-identified token with the user's segment set and expiry encrypted inside. Publisher code still calls `TelcoAds.init()` then `TelcoAds.getSid()`, but the `init()` configuration is copied as-is from the integration snippet in the TelcoAds Portal. Partners on Web SDK v2.0.1 should read [Upgrading from Web SDK v2.0.1](#upgrading-from-web-sdk-v201).

## Contents

- [Overview](#overview)
  - [Ad targeting flow](#ad-targeting-flow)
  - [Roles](#roles)
- [Website integration with the Web SDK](#website-integration-with-the-web-sdk)
  - [Installing the SDK](#installing-the-sdk)
  - [Embedding and initialization](#embedding-and-initialization)
  - [`init()` options](#init-options)
  - [SDK behavior](#sdk-behavior)
  - [Integration notes](#integration-notes)
  - [Upgrading from Web SDK v2.0.1](#upgrading-from-web-sdk-v201)
  - [Post-integration checklist](#post-integration-checklist)
- [Backend integration with the TelcoAds API](#backend-integration-with-the-telcoads-api)
  - [General conventions](#general-conventions)
  - [Endpoints](#endpoints)
- [API reference](#api-reference)
  - [Identification API — GET /ident](#identification-api--get-ident)
  - [Fallback result — GET /ident/result](#fallback-result--get-identresult)
  - [Segment Matching API — POST /api/v1/matching/deidentified](#segment-matching-api--post-apiv1matchingdeidentified)
- [Error handling and retries](#error-handling-and-retries)

## Overview

### Ad targeting flow

TelcoAds provides 2 APIs for the ad targeting flow:

- **Identification API — `GET /ident`** (called by the SDK): issues a de-identified token (`sid`) for the user's visit.
- **Segment Matching API — `POST /api/v1/matching/deidentified`** (called from the DSP backend): matches the segments contained in the `sid` against the segments the DSP is interested in.

`GET /ident/result` is a fallback API that the SDK calls on its own; partners do not call it directly.

```mermaid
sequenceDiagram
    participant B as Browser (SDK)
    participant T as TelcoAds
    participant G as Carrier auth gateway
    participant D as DSP (server)
    B->>T: GET /ident
    alt Valid sid already exists
        T-->>B: status = ok, ident_token (sid), ttl
    else No sid yet
        T-->>B: authorize_url, state_id
        B->>G: open authorize_url in a hidden iframe
        G->>T: identify subscriber, redirect back to TelcoAds
        T-->>B: result via postMessage (fallback: GET /ident/result)
    end
    B->>D: ad request with sid
    D->>T: POST /api/v1/matching/deidentified
    T-->>D: matched_segment_ids
```

Steps:

1. The SDK calls `GET /ident`. If a valid `sid` already exists for the same Publisher and the same access network, TelcoAds returns it immediately.
2. Otherwise TelcoAds returns the carrier gateway URL. The SDK opens it in a hidden iframe. The gateway identifies the subscriber over the mobile network and redirects back to TelcoAds.
3. TelcoAds issues the `sid` and sends the result to the Publisher page via `postMessage`. In parallel, the SDK polls `GET /ident/result`.
4. The Publisher attaches the `sid` to the ad request sent to the DSP. The DSP calls the Segment Matching API from its backend.

The APIs never return the phone number or any direct identifier of the user. The `sid` is encrypted and only TelcoAds can read it. Publishers and DSPs cannot decrypt it.

**Identification coverage:** TelcoAds can only identify Viettel mobile subscribers on the Viettel mobile data network in Vietnam. Users on Wi-Fi, another mobile network or outside Vietnam get `no_match`, and `getSid()` returns `null`. This is expected. When testing from outside Vietnam, every call returns `null`.

### Roles

| Term | Definition | Role in TelcoAds | Example |
|---|---|---|---|
| **Publisher** | Owner of the user touchpoint. | Embeds the Web SDK. The SDK calls `GET /ident` when a user visits to obtain a `sid`. Each Publisher has its own `client_id` and `sid` lifetime. | News or content website with the SDK. |
| **DSP** | Buy-side advertising platform. | Calls the Segment Matching API from its backend with the `sid` received in the ad request. Uses its own certificate and credentials. | Partner's programmatic buying system. |
| **Data Vendor** | Provider of segment data. | Supplies the segment set encrypted into the `sid`. Viettel assigns Data Vendors to Publishers in the Portal. | Viettel's data partner. |
| **Site** | A specific website of a Publisher. | Identified by `site_id` in the identification request. | Publisher A runs `news.example` and `sport.example`, two different Sites. |

## Website integration with the Web SDK

The Web SDK runs on the Publisher's website to obtain a `sid` when a user visits and pass it, with the ad request, to the Adtech/DSP system.

The SDK is a single vanilla JS file (about 5.8 KB) with no dependencies and no build step. It calls `GET /ident`, opens the authentication gateway in a hidden iframe when needed, and returns the `sid` to the page. The Segment Matching API is a server-to-server call by the DSP; the SDK does not call it.

### Installing the SDK

The SDK is released as `telcoads-live-sdk.min.js`. The download URL and the `integrity` value are included in the integration snippet Viettel issues to each Publisher in the TelcoAds Portal (**Partner management → Service configuration → Issue SDK**). Partners do not need to, and should not, configure the base URL or environment themselves.

Keep the `integrity` attribute so the browser refuses to run the file if its content changes. If you self-host, use the exact file Viettel provides and keep the same `integrity` value.

Do not change the endpoint. Do not embed DSP credentials in the SDK or the browser. The Segment Matching API must be called from a backend.

### Embedding and initialization

Paste the integration snippet from the Portal into your page as-is. Example (real values come from the Portal):

```html
<script src="https://{{cdn-host}}/telcoads-live-sdk.min.js"
        integrity="sha384-{{SRI hash issued by the Portal}}"
        crossorigin="anonymous"></script>
<script>
  TelcoAds.init({
    mode: 'kdd',                       // service flow configured in the Portal, keep as-is
    partnerId: '{{data-vendor-id}}',   // Data Vendor, keep as-is
    siteId: '{{site-id}}',             // website code, may change, must not contain ~
    clientId: '{{publisher-client-id}}', // Publisher code issued by TelcoAds
    endpoint: 'https://{{api-host}}/identify' // keep as-is; the SDK calls /ident
  });

  // when sending the ad request:
  TelcoAds.getSid().then(function (sid) {
    // sid is a string -> attach it to the ad request sent to Adtech/DSP
    // sid is null     -> send the ad request WITHOUT sid (non-personalized ads)
  });
</script>
```

- `getSid()` never throws or rejects. Every error resolves to `null` so the Publisher's ad flow is never interrupted.
- `init()` throws `TypeError` immediately on bad configuration: missing `siteId`, `clientId` or `endpoint`; `endpoint` not https or not ending in `/ident` or `/identify`; `siteId` containing `~`. If configuration comes from a dynamic source (environment variables, CMS…), wrap `init()` in `try/catch`.
- Attach the `sid` to the ad request as your Adtech/DSP specifies (field name is defined by the Adtech). TelcoAds does not define where it goes.

### `init()` options

| Option | Required | Default | Description |
|---|---|---|---|
| `siteId` | Yes | — | Website code. Must not contain `~`. |
| `clientId` | Yes | — | Publisher code issued by TelcoAds. A wrong or inactive value returns `401`. |
| `endpoint` | Yes | — | Identification server URL, https, ending in `/ident` or `/identify` (per the Portal snippet). The SDK always calls `GET /ident` on this server. The `/identify` suffix in the Portal snippet is not the retired SDK v1 `POST /identify` API. |
| `mode`, `partnerId` | Per Portal snippet | — | Keep as in the integration snippet. |
| `channelType` | No | `website` | `website` or `app`. |
| `timeoutMs` | No | `15000` | Maximum wait for the `/ident` request. On timeout the SDK returns `null`. |
| `vtnetTimeoutMs` | No | `120000` | Maximum wait for the result of authentication through the carrier gateway. See the timing notes in [Integration notes](#integration-notes). |
| `popup` | No | `false` | `false`: open the gateway in a hidden iframe, no user action needed. `true`: open it in a pop-up window; `getSid()` must then be called inside a click handler. |
| `onAuthUrl` | No | — | Only with `popup: true`. Function that receives the gateway URL when the browser blocks the pop-up, so the page can show a link for the user to tap. |
| `apiKey` | No | — | API Gateway plan key issued by Viettel (if any). Public value, not a password. |

### SDK behavior

- The `sid` and its expiry are stored in localStorage under the key `telcoads:sid`. The expiry follows the `ttl` returned by the server (seconds the `sid` remains valid). The SDK subtracts a 5-second margin and re-identifies when the `sid` expires, or when the stored record belongs to another site, Publisher or configuration.
- Several ad slots calling `getSid()` at the same time share one identification session (single-flight).
- When a result already exists, `/ident` returns the `sid` immediately without the gateway.
- Otherwise the SDK opens the gateway in a hidden iframe (or a pop-up with `popup: true`) and receives the result via `postMessage`. It only accepts messages from the TelcoAds server and the matching session nonce. In parallel, the SDK polls `/ident/result` every 1.5 seconds in case the message is blocked or lost.
- Not identifiable (`no_match`: Wi-Fi, outside the Viettel network), wrong `clientId` (401) or temporary errors (429, 5xx, timeout, network error): returns `null` and stores nothing in localStorage. The next `getSid()` call retries.
- The cause of the last call is available from `TelcoAdsLive.inspect()` (fields `source`, `status`, `error`).
- If the browser blocks localStorage (private mode, quota exceeded), the SDK falls back to in-memory storage for the page session.
- The SDK only uses the VTNET flow and never calls `POST /identify`.

### Integration notes

- The page embedding the SDK must be served over HTTPS. TelcoAds rejects (400) identification requests from `http://` pages, except `http://localhost` for development.
- On first visit with no `sid`, the SDK opens the gateway in a hidden iframe on its own: no click is needed, and `getSid()` can be called on page load. Only with `popup: true` must it be called inside a click/tap, and you should pass `onAuthUrl` to show a link when the pop-up is blocked.
- Timing: in the slowest case `getSid()` resolves after about `timeoutMs` plus the gateway authentication time (at most `vtnetTimeoutMs`). With a valid `sid`, `getSid()` resolves immediately. Do not block page rendering on `getSid()`.
- An identification session expires after 120 seconds (`expire_in`) and the result is kept for only 60 seconds. Setting `vtnetTimeoutMs` above 120000 does not yield more results. You may set it lower than the default to fit the time budget of your ad flow.
- If the site uses a Content-Security-Policy, add `script-src` for the SDK's CDN host and `connect-src` for the TelcoAds identification server. Because the gateway opens in a hidden iframe, also add `frame-src` for the carrier gateway host (provided by Viettel per environment) and the TelcoAds identification server.
- Remove Web SDK v2.0.1 (`telcoads-sdk-v2.min.js`) from the page before embedding this version. Both use the global `TelcoAds`.
- Never embed DSP credentials in a web page. The Segment Matching API is always called from a backend.
- The `sid` lifetime is configured by Viettel per Publisher (60 to 86,400 seconds, default 300). An expired `sid` cannot be used for segment matching.
- Treat `sid = null` as normal (Wi-Fi, outside the Viettel network…): still send the ad request, just without segment data.

### Upgrading from Web SDK v2.0.1

| Item | v2.0.1 | v3.0 (de-identified) |
|---|---|---|
| File | `dist/telcoads-sdk-v2.min.js` (jsDelivr) | `telcoads-live-sdk.min.js`, URL and `integrity` in the Portal snippet |
| `sid` type | Session identifier, segments looked up on the server | De-identified token containing the segment set and expiry |
| Authentication gateway | Hidden iframe | Hidden iframe (default); `popup: true` for a pop-up window |
| `init()` options | `siteId`, `clientId`, `identUrl`, `timeoutMs`, `authTimeoutMs`, `negativeTtlS`, `debug` | `mode`, `partnerId`, `siteId`, `clientId`, `endpoint` (from the Portal); optional `timeoutMs`, `vtnetTimeoutMs`, `popup`, `onAuthUrl`, `apiKey`, `channelType` |
| Expiry in the result | `expire_time` (Unix time, seconds) | `ttl` (seconds remaining); the real expiry is inside the `sid` |
| `sid` lifetime | Fixed 300 seconds | Per Publisher (60 to 86,400 seconds, default 300) |
| Negative-result caching | `negativeTtlS`, 10-second pause on temporary errors | None; the next call retries |
| Segment matching | `POST /v1/match` | `POST /api/v1/matching/deidentified` (DCR, mTLS) |
| Segment catalog | `GET /v1/segments` | Provided by Viettel to DSPs through the DCR channel |

Upgrade steps:

1. Get the new integration snippet from the TelcoAds Portal (or from Viettel).
2. Remove the `<script>` tag for `telcoads-sdk-v2.min.js` and the old `init()` block, then paste the new snippet as-is.
3. Check your Content-Security-Policy (if any) against [Integration notes](#integration-notes).
4. Ask your DSP to move to the [new Segment Matching API](#segment-matching-api--post-apiv1matchingdeidentified).

### Post-integration checklist

| Scenario | Expected result |
|---|---|
| Open the page on Viettel 4G/5G (Wi-Fi off), call `getSid()` | No window appears. `getSid()` returns a `sid` string (not `null`). |
| Call `getSid()` again while the `sid` is valid | Returns the same `sid` with no network request. `TelcoAdsLive.inspect().source` is `cache`. |
| Open the page on Wi-Fi or another network | `getSid()` returns `null`. Page and ads keep working. |
| Wrong `clientId` | `getSid()` returns `null`. `TelcoAdsLive.inspect().error` is `UNAUTHORIZED`. |

After changing configuration, clear the SDK's stored result with `localStorage.removeItem("telcoads:sid")` and reload. When asking TelcoAds for support, include the `request_id` (in the response under the DevTools Network tab, or in `TelcoAdsLive.inspect().body`).

## Backend integration with the TelcoAds API

This section applies to DSPs calling the Segment Matching API from their backend. Fill in these values for the environment TelcoAds assigns you:

| Variable | Example | Notes |
|---|---|---|
| `TELCOADS_DCR_BASE_URL` | `https://{{dcr-host}}` | Base URL of the Segment Matching API for the environment. No trailing `/`. |
| `DSP_CLIENT_ID` | `{{dsp-client-id}}` | DSP code issued by TelcoAds. |
| `DSP_CLIENT_SECRET` | `{{dsp-client-secret}}` | DSP secret. Keep it in a secret manager, never in source code or logs. |
| Client certificate (mTLS) | Certificate and private key files | Issued or signed by TelcoAds; used for the TLS connection to the Segment Matching API. |

### General conventions

- All traffic uses HTTPS. Requests and responses are UTF-8 JSON. The Segment Matching API also requires mutual TLS (mTLS).
- For POST, send `Content-Type: application/json` and `Accept: application/json`.
- Use the base URL TelcoAds assigned. Credentials are not interchangeable across environments.
- The `sid` lifetime follows each Publisher's configuration (default 300 seconds). An expired `sid` cannot be used for segment matching.

The Identification API returns errors as JSON:

```json
{
  "error_code": "INVALID_INPUT",
  "error_message": "Dữ liệu đầu vào không hợp lệ",
  "request_id": "04622c5a1a2c427783c100e6e77ea65c"
}
```

The Segment Matching API wraps results in a common envelope: `success`, `error_code`, `error_message`, `data` (only on success).

`error_message` text may change without notice. `error_code` is what your application should handle. `request_id` is for support lookups.

### Endpoints

| API | Caller | Purpose | Authentication |
|---|---|---|---|
| `GET /ident` | Publisher SDK | Open an identification session through the gateway, or return the `sid` directly when a result already exists | Valid Publisher `client_id` + Origin |
| `GET /ident/result` | Publisher SDK | Fetch the result when `postMessage` was not received (fallback) | Matching Origin and session nonce |
| `POST /api/v1/matching/deidentified` | DSP server | Match the segments in the `sid` against target segments | mTLS + DSP credentials; valid `sid` |

## API reference

### Identification API — GET /ident

Opens an identification session for a visit. The SDK handles all of this. The details below help partners understand the flow, test their integration and investigate incidents. Success does not mean the user has a matching segment; segment results come from the Segment Matching API.

Three steps:

1. The SDK calls `GET /ident`.
2. The SDK opens the gateway's `authorize_url` in a hidden iframe (or a pop-up with `popup: true`). The gateway identifies the subscriber and redirects to TelcoAds.
3. TelcoAds sends the result to the Publisher page via `postMessage` and keeps it for 60 seconds so the SDK can fetch it through `GET /ident/result` if needed.

#### Endpoint

```
GET {{TELCOADS_BASE_URL}}/ident?site_id={{site-id}}&client_id={{publisher-client-id}}&nonce={{nonce}}&channel_type=website
```

`{{TELCOADS_BASE_URL}}` is the identification server in the `endpoint` option of the Portal snippet, without the trailing `/identify` or `/ident`. For example, if `endpoint` is `https://{{api-host}}/identify`, then `{{TELCOADS_BASE_URL}}` is `https://{{api-host}}`.

#### Headers

| Name | Required | Example | Description |
|---|---|---|---|
| `Origin` | Yes (set by the browser) | `https://news.example.vn` | Publisher page origin, must be HTTPS. The result is only delivered to this origin. |
| `X-Gravitee-Api-Key` | When issued by Viettel | `{{api-key}}` | API Gateway plan key. Sent by the SDK when `apiKey` is set. |
| `Accept` | Recommended | `application/json` | Expected response type. |

#### Query parameters

| Field | Type | Required | Validation | Description |
|---|---|---|---|---|
| `site_id` | string | Yes | Not empty; no `~` | Publisher website code. |
| `client_id` | string | Yes | Active Publisher with the VTNET de-identification service | Publisher code issued by TelcoAds. |
| `nonce` | string | Yes | Exactly 24 hex characters | Random session value generated by the SDK, used to match the result to the session. |
| `channel_type` | string | No | `website` or `app` | Access channel. |

```
GET /ident?site_id=news.vn&client_id={{publisher-client-id}}&nonce=9f2c4a7be01d35c68a4b17e2&channel_type=website
```

#### Success response — 200 OK

There are two forms of 200 response.

**Form 1 — gateway required** (no `status` field):

| Field | Type | Description |
|---|---|---|
| `authorize_url` | string | Gateway URL for the SDK to open in a hidden iframe. Single use, must be opened immediately. |
| `state_id` | string | Identification session ID, used with `GET /ident/result`. |
| `expire_in` | integer | Seconds the session remains valid, default 120. |
| `error_code` | string | Empty string on success. |
| `error_message` | string | Empty string on success. |
| `request_id` | string | Trace ID of the request; include it when asking TelcoAds for support. |

```json
{
  "authorize_url": "https://{{auth-host}}/...",
  "state_id": "kdd_3f9a1c0e7b2d4e5f8a6b9c0d1e2f3a4b",
  "expire_in": 120,
  "error_code": "",
  "error_message": "",
  "request_id": "7bfaae7e8e67f34a71a8b7250c999f78"
}
```

**Form 2 — immediate result** (has a `status` field): an `ok` result (valid `sid` already exists) or `no_match` is returned directly. Same structure as [Identification result](#identification-result); no gateway needed.

#### Identification result

When the gateway finishes, TelcoAds posts a JSON object to the Publisher page via `postMessage`. The same object is returned in form 2 of `/ident` and by `/ident/result`.

| Field | Type | Description |
|---|---|---|
| `source` | string | Always `telcoad-ident`. The SDK uses it to filter messages. |
| `status` | string | `ok`: identified. `no_match`: not identifiable (Wi-Fi, outside the Viettel network). `error`: processing error, see `error_code`. `pending`: only from `/ident/result`. |
| `ident_token` | string | Only when `status = ok`. This is the `sid` used for segment matching. |
| `ttl` | integer | Only when `status = ok`. Seconds the `sid` remains valid at response time, up to the Publisher's configured lifetime (default 300). |
| `nonce` | string | The `nonce` the SDK sent to `/ident`. |
| `error_code` | string | Empty string when there is no error. |
| `error_message` | string | Empty string when there is no error. |
| `request_id` | string | Trace ID of the request; include it when asking TelcoAds for support. |

```json
{
  "source": "telcoad-ident",
  "status": "ok",
  "ident_token": "{{opaque-sid}}",
  "ttl": 300,
  "nonce": "9f2c4a7be01d35c68a4b17e2",
  "error_code": "",
  "error_message": "",
  "request_id": "5d0f6c1e9a3b4c7d8e2f1a0b9c8d7e6f"
}
```

`no_match` is not an error. It is a valid result when the user is outside identification coverage. Fall back to non-personalized ads.

#### Error codes

HTTP errors from `GET /ident` and `GET /ident/result`:

| HTTP | `error_code` | Common cause | Action |
|---|---|---|---|
| 400 | `INVALID_INPUT` | Missing or empty `site_id`, `client_id`; `site_id` contains `~`; `nonce` is not 24 hex characters; calling page is not HTTPS (missing or wrong Origin). | Fix the integration; do not retry with the same data. |
| 401 | `UNAUTHORIZED` | `client_id` does not exist, is inactive or lacks the Publisher role. | Check clientId and environment. Contact TelcoAds if needed. |
| 400 | `STATE_INVALID` | `/ident/result` called from another origin or with a different `nonce`. | Do not retry. |
| 400 | `STATE_EXPIRED` | `/ident/result`: session expired (default 120 seconds) or result already read. | Stop polling; the SDK returns `null`. |
| 404 | `IDENT_DISABLED` | Identification is not enabled in the environment being called. | Contact TelcoAds. |
| 503 | `KDD_UNAVAILABLE` | The Publisher does not have the VTNET de-identification service enabled. | Contact TelcoAds. |
| 429 | `RATE_LIMIT_EXCEEDED` | Too many identification requests. | The SDK returns `null`; the next call retries. |
| 500 | `INTERNAL_ERROR` | System error. | The SDK returns `null`. Note the `request_id` and contact Viettel if it persists. |

Errors inside the Identification result (`status = error`):

| `error_code` | Common cause |
|---|---|
| `VTNET_TIMEOUT`, `VTNET_AUTH_FAILED`, `VTNET_BAD_RESPONSE` | Error during subscriber authentication (slow, rejected or invalid response). The list may change; no per-code handling needed. |
| `DCR_UNAVAILABLE` | Segment data system temporarily unavailable. |
| `STATE_INVALID` | Invalid session (different access network or partner than when the session opened). |
| `INTERNAL_ERROR` | System error. |

The SDK handles all of the above and returns `null`; partners need no special handling. Include the `request_id` when asking TelcoAds for support.

### Fallback result — GET /ident/result

Used when the page does not receive `postMessage` (iframe or window blocked, message lost…). The result is kept for 60 seconds, can be read only once, and is only returned to the same origin with the same `nonce` that opened the session. The SDK performs this step itself: it polls every 1.5 seconds from the moment the gateway opens and stops once it has a result.

#### Endpoint

```
GET {{TELCOADS_BASE_URL}}/ident/result?state_id={{state-id}}&nonce={{nonce}}&channel_type=website
```

#### Query parameters

| Field | Type | Required | Validation | Description |
|---|---|---|---|---|
| `state_id` | string | Yes | Value received from `/ident` | Identification session ID. |
| `nonce` | string | Yes | Same `nonce` sent to `/ident` | Random session value. |
| `channel_type` | string | No | `website` or `app` | Access channel, same value as sent to `/ident`. Sent by the SDK. |

#### Success response — 200 OK

The response is an [Identification result](#identification-result), where `status` may also be `pending`: no result yet, ask again later. An expired session or an already-read result returns HTTP 400 `STATE_EXPIRED`; stop polling.

```json
{
  "source": "telcoad-ident",
  "status": "pending",
  "error_code": "",
  "error_message": "",
  "request_id": "0a1b2c3d4e5f60718293a4b5c6d7e8f9"
}
```

HTTP error codes: see the Identification API [Error codes](#error-codes).

### Segment Matching API — POST /api/v1/matching/deidentified

The DSP server uses this API to check which target segments match the user holding a `sid`. It returns only segments that are in the `sid`, in the submitted list, and currently active.

Never call this endpoint from a browser: it is server-to-server. Do not log the `sid` or send it to third-party analytics.

#### Endpoint and authentication

```
POST {{TELCOADS_DCR_BASE_URL}}/api/v1/matching/deidentified
X-Client-Id: {{dsp-client-id}}
X-Client-Secret: {{dsp-client-secret}}
Content-Type: application/json
```

The connection uses mutual TLS (mTLS) with the DSP's client certificate. Only credentials registered with the DSP role can call this endpoint. Never pass `client_secret` in a query string or application logs.

#### Request body

| Field | Type | Required | Validation | Description |
|---|---|---|---|---|
| `sid` | string | Yes | Not empty; a valid, unexpired `sid` issued by TelcoAds | Value from `TelcoAds.getSid()` (the `ident_token` field of the Identification API). |
| `segment_ids` | array\<string\> | Yes | Non-empty list; each code in the form `SEG-n` and present in the catalog | Segment codes to match. |

```json
{
  "sid": "{{opaque-sid}}",
  "segment_ids": ["SEG-1001", "SEG-1002", "SEG-1003"]
}
```

#### Success response — 200 OK

| Field | Type | Description |
|---|---|---|
| `success` | boolean | `true` on success. |
| `error_code` | string | `SUCCESS` on success. |
| `error_message` | string | Empty string on success. |
| `data.matched_segment_ids` | array\<string\> | Matching segments. An empty array is a valid result: the user is in none of the requested segments. |
| `data.server_time` | string | Server processing time. |

```json
{
  "success": true,
  "error_code": "SUCCESS",
  "error_message": "",
  "data": {
    "matched_segment_ids": ["SEG-1003"],
    "server_time": "{{server-time}}"
  }
}
```

#### Error codes

On error: `success = false`, no `data`.

| HTTP | `error_code` | Common cause | Action |
|---|---|---|---|
| 400 | `INVALID_INPUT` | Invalid JSON; missing or empty `sid`, `segment_ids`; malformed or unknown segment code. | Fix the request; do not retry with the same data. |
| 400 | `SID_INVALID` | `sid` is malformed or has been tampered with. | Do not retry. |
| 401 / 403 | `CALLER_UNAUTHORIZED` | Missing or wrong credentials, certificate mismatch, credentials without the DSP role. | Check credentials, certificate and environment; do not retry. |
| 403 | `PARTNER_NOT_ALLOWED` | The partner in the `sid` is inactive, or the DSP is not allowed to match for this partner. | Do not retry; contact TelcoAds. |
| 404 | `SID_NOT_FOUND` | The `sid` has expired. | Treat as no match; a new `sid` comes with the next visit. |
| 429 | `RATE_LIMITED` | DSP call limit exceeded. | Limited retries with exponential backoff. |
| 500 | `INTERNAL_ERROR` | System error. | Limited retries with exponential backoff; if still failing, use the non-personalized path. |

## Error handling and retries

| Error group | Examples | Retry policy | Recommended action |
|---|---|---|---|
| Request errors | 400 `INVALID_INPUT`, 400 `SID_INVALID` | No | Fix the data or the integration code. |
| Authentication / authorization | 401 `UNAUTHORIZED`, 401/403 `CALLER_UNAUTHORIZED`, 400 `STATE_INVALID`, 403 `PARTNER_NOT_ALLOWED`, 503 `KDD_UNAVAILABLE` | No | Check credentials, environment and integration permissions. |
| No data (business result) | `status` `no_match`, 404 `SID_NOT_FOUND`, empty `matched_segment_ids` | Do not repeat the same request | Fall back to non-personalized ads. |
| Temporary, identification side | 429, subscriber authentication errors, `STATE_EXPIRED`, `DCR_UNAVAILABLE`, timeout | Handled by the SDK | The SDK returns `null`. Do not write your own loop around `getSid()`. |
| Temporary, backend side | 429 `RATE_LIMITED`, 500 `INTERNAL_ERROR` from the Segment Matching API | Yes, limited | Exponential backoff, e.g. at most 2–3 attempts. Do not let retries push the ad path past your time budget. |

Backoff example: wait randomly around 100 ms, 300 ms, 900 ms; stop as soon as ad processing time runs low. Do not reopen an identification session as a substitute for a valid `no_match` result.
