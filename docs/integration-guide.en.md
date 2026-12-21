# TelcoAds integration for websites and DSPs

Web SDK **v3.1.0** · Guide 3.1 · 21 Dec 2026 · [Tiếng Việt](integration-guide.md)

Web SDK **v3.1.0** gives the website a `sid` to include in ad requests. Viettel configures one service per Publisher in the TelcoAds Portal. The service determines the type of `sid` and the matching endpoint for the demand-side platform (DSP).

[Website setup](#website-integration-with-the-web-sdk) · [Testing](#post-integration-checklist) · [Backend](#backend-integration-with-the-telcoads-api) · [VTNET](#identification-api--get-ident) · [VAAA](#vaaa--post-identify) · [Retries](#error-handling-and-retries)

## Overview

### Ad targeting flow

| Portal service | SDK configuration | SDK request | DSP matching endpoint |
|---|---|---|---|
| VAAA identification | `mode: 'vaaa'` | `POST /identify` | `POST /v1/match` |
| VAAA de-identification | `mode: 'kdd'`, `numberSource: 'vaaa'` | `POST /identify` | `POST /api/v1/matching/deidentified` |
| VTNET de-identification | `mode: 'kdd'`, `numberSource: 'vtnet'` | `GET /ident` | `POST /api/v1/matching/deidentified` |

VAAA uses the mobile IP address of the request. VTNET can open a carrier gateway. The two de-identification services return an encrypted token containing segments and an expiry. VAAA identification returns an identifier. The website forwards the `sid` unchanged. These APIs do not return phone numbers.

**VTNET de-identification** follows this sequence when the SDK has no cached token.

```mermaid
sequenceDiagram
    participant B as Browser (SDK)
    participant T as TelcoAds
    participant G as Carrier auth gateway
    participant D as DSP (server)
    B->>T: GET /ident
    alt Valid sid already exists
        T-->>B: status = ok, ident_token (sid), ttl
    else Subscriber cannot be identified
        T-->>B: status = no_match
    else Authentication required
        T-->>B: authorize_url, state_id
        B->>G: open authorize_url in a hidden iframe
        G->>T: identify subscriber, redirect back to TelcoAds
        par Receive result
            T-->>B: postMessage
        and Poll for a result
            B->>T: GET /ident/result
        end
    end
    alt SDK returns a sid
        B->>D: ad request with sid
        D->>T: POST /api/v1/matching/deidentified
        T-->>D: matched_segment_ids
    else No sid available
        B->>D: ad request without sid
    end
```

### Roles

The Publisher embeds the SDK on each site identified by `siteId`. The Data Vendor provides audience segments. The DSP backend checks the visitor's segments against the campaign targets. Without a `sid`, the DSP skips matching and can still serve an ad.

## Website integration with the Web SDK

### Installing the SDK

The SDK is released as `telcoads-live-sdk.min.js`. The download URL and the `integrity` value are included in the integration snippet Viettel issues to each Publisher in the TelcoAds Portal (**Partner management → Service configuration → Issue SDK**). Partners do not need to, and should not, configure the base URL or environment themselves.

Keep the `integrity` attribute so the browser refuses to run the file if its content changes. If you self-host, use the exact file Viettel provides and keep the same `integrity` value.

Do not change the endpoint. Do not embed DSP credentials in the SDK or the browser. The Segment Matching API must be called from a backend.

### Embedding and initialization

This example uses VTNET de-identification. Replace both scripts with the Portal snippet for the Publisher. VAAA identification omits `partnerId` and `numberSource`. VAAA de-identification uses `mode: 'kdd'` with `numberSource: 'vaaa'`.

```html
<script src="https://{{cdn-host}}/telcoads-live-sdk.min.js"
        integrity="sha384-{{SRI hash issued by the Portal}}"
        crossorigin="anonymous"></script>
<script>
  TelcoAds.init({
    mode: 'kdd',                       // service flow configured in the Portal, keep as-is
    numberSource: 'vtnet',
    partnerId: '{{data-vendor-id}}',   // Data Vendor, keep as-is
    siteId: '{{site-id}}',             // website code, may change, must not contain ~
    clientId: '{{publisher-client-id}}', // Publisher code issued by TelcoAds
    endpoint: 'https://{{api-host}}/identify'
  });
</script>
```

- `getSid()` never throws or rejects. Every error resolves to `null` so the Publisher's ad flow is never interrupted.
- `init()` throws `TypeError` immediately on bad configuration: missing `siteId`, `clientId` or `endpoint`; `endpoint` not https or not ending in `/ident` or `/identify`; `siteId` containing `~`. If configuration comes from a dynamic source (environment variables, CMS…), wrap `init()` in `try/catch`.
- Attach the `sid` to the ad request as your Adtech/DSP specifies (field name is defined by the Adtech). TelcoAds does not define where it goes.

### Sending the ad request

This example waits up to 200 ms. Adapt the deadline, field name and `sendAdRequest` function to the DSP. Send the request once even if the SDK responds late.

```js
async function requestAd(slotId) {
  const request = { slotId };
  try {
    const sid = await Promise.race([
      TelcoAds.getSid(),
      new Promise(resolve => setTimeout(() => resolve(null), 200))
    ]);
    if (sid) request.sid = sid;
  } catch {
    // Continue without a sid if the SDK fails to load.
  }
  return sendAdRequest(request);
}

requestAd('banner-top');
```

### `init()` options

| Option | Required | Default | Description |
|---|---|---|---|
| `siteId` | Yes | — | Website code. Must not contain `~`. |
| `clientId` | Yes | — | Publisher code issued by TelcoAds. A wrong or inactive value returns `401`. |
| `endpoint` | Yes | — | HTTPS URL ending in `/ident` or `/identify`. The SDK selects the path for the service on the same host. |
| `mode`, `numberSource`, `partnerId` | Per Portal | — | Keep the fields supplied for the [configured service](#ad-targeting-flow). |
| `channelType` | No | `website` | `website` or `app`. |
| `timeoutMs` | No | `15000` | Initial timeout in ms for `GET /ident` or `POST /identify`. |
| `negativeTtlS` | No | `60` | VAAA only. Seconds to pause after HTTP 401 or 404. |
| `vtnetTimeoutMs` | No | `120000` | VTNET only. Maximum time in ms to wait for carrier authentication. |
| `popup` | No | `false` | VTNET only. Use a hidden iframe by default. For a pop-up, set `true` and call `getSid()` on a click or tap. |
| `onAuthUrl` | No | — | VTNET only. If the pop-up is blocked, the callback receives the gateway URL so the site can show a link. |
| `apiKey` | No | — | API Gateway plan key issued by Viettel (if any). Public value, not a password. |

### SDK behavior

- The SDK shares one in-flight request between concurrent calls. It caches the result in memory and in `localStorage` under `telcoads:sid`. If storage is blocked, the page can still reuse the in-memory result.
- The SDK checks the site, Publisher, service host and path, channel, API key and source (VAAA or VTNET). It stops using the cached value five seconds before expiry, based on `ttl` or `expire_time`.
- VAAA uses one `POST /identify` without a gateway. After HTTP 401 or 404, `getSid()` returns `null` immediately during the pause. Temporary server or network errors do not trigger this pause.
- VTNET can return a result immediately. During authentication the SDK listens for `postMessage` and polls `GET /ident/result` every 1.5 seconds. VTNET does not cache negative results.

### Integration notes

- Serve the page over HTTPS. Use `http://localhost` for local development. Do not block rendering while waiting for the SDK.
- Allow the SDK host in `script-src` and the TelcoAds identification host in `connect-src`. For the VTNET iframe, also allow the carrier gateway and the identification host in `frame-src`.
- VTNET may take up to `timeoutMs` plus `vtnetTimeoutMs`. The default session lasts 120 seconds. A longer client timeout cannot extend that session.
- Viettel configures the lifetime per Publisher (60 to 86,400 seconds, default 300). Keep DSP secrets and matching calls on the backend.

### Upgrading from v3.0

Existing v3.0 snippets with `mode: 'kdd'` and no `numberSource` still use VTNET. When changing services, replace the entire snippet from the Portal and confirm the matching endpoint with the DSP. For self-hosting, update the [SDK file and integrity value](../README.en.md#release-file) together.

### Upgrading from Web SDK v2.0.1

1. Remove `telcoads-sdk-v2.min.js` and the old `init()` block. Both SDK versions use the same global `TelcoAds` object.
2. Paste the new Portal snippet. Keep `getSid()`. Replace `identUrl` with `endpoint` and remove `debug`. VTNET uses `vtnetTimeoutMs` in place of `authTimeoutMs`. Only VAAA uses `negativeTtlS`.
3. Keep `POST /v1/match` for VAAA identification. For de-identification, switch to the [DCR matching endpoint](#segment-matching-api--post-apiv1matchingdeidentified) and get the segment catalog through DCR.

### Post-integration checklist

Use the [sample page](../examples/basic-website/index.html) over HTTPS. After changing networks on the test page, run `localStorage.removeItem('telcoads:sid')` and reload the page.

| Scenario | Expected behavior |
|---|---|
| Viettel 4G/5G in Vietnam, Wi-Fi off, no cached value | VAAA sends `POST /identify`. VTNET sends `GET /ident`. Check the DSP request for a `sid` when one arrives in time. |
| Repeat while cached | `TelcoAdsLive.inspect().source` is `cache`. No new request is sent. |
| Wi-Fi or another carrier | VTNET can return `no_match` and VAAA can return `IDENTIFY_FAILED`. The ad request still goes out without `sid`. |
| HTTP 401 | Check the Publisher ID, service and environment. For VAAA, `source` reads `nghỉ sau không match` during the pause after 401 or 404. |
| Slow response or missing SDK | Send one request per slot without `sid` when the deadline expires. |

Inspect `source`, `status`, `error` and `body?.request_id` with `TelcoAdsLive.inspect()`. Do not log the full response or token. If `init()` throws, check the required fields and URL. For VTNET gateway issues, check the iframe and CSP.

## Backend integration with the TelcoAds API

**VAAA identification** uses `POST /v1/match` as documented in VT Segment Phase 1. **VAAA and VTNET de-identification** use DCR. The following credentials and matching instructions apply to the two de-identification services.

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
| `POST /identify` | Publisher SDK | Identify the subscriber via VAAA | Active Publisher with VAAA enabled |
| `GET /ident` | Publisher SDK | Open an identification session through the gateway, or return the `sid` directly when a result already exists | Valid Publisher `client_id` + Origin |
| `GET /ident/result` | Publisher SDK | Poll while waiting for `postMessage` | Matching Origin and session nonce |
| `POST /api/v1/matching/deidentified` | DSP server | Match the segments in the `sid` against target segments | mTLS + DSP credentials; valid `sid` |

## API reference

### Identification API — GET /ident

This endpoint and `GET /ident/result` apply only to VTNET de-identification. Both VAAA services use [POST /identify](#vaaa--post-identify).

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

For de-identification only, the DSP server uses this API to check which target segments match the user holding a `sid`. It returns only segments that are in the `sid`, in the submitted list, and currently active.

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
| `sid` | string | Yes | Not empty; a valid, unexpired `sid` issued by TelcoAds | Pass the value from `TelcoAds.getSid()` unchanged. It comes from `ident_token` for VTNET and `sid` for VAAA de-identification. |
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

The table covers VTNET and DCR. For VAAA identification requests, follow the [VAAA error table](#vaaa--post-identify).

| Error group | Examples | Retry policy | Recommended action |
|---|---|---|---|
| Request errors | 400 `INVALID_INPUT`, 400 `SID_INVALID` | No | Fix the data or the integration code. |
| Authentication / authorization | 401 `UNAUTHORIZED`, 401/403 `CALLER_UNAUTHORIZED`, 400 `STATE_INVALID`, 403 `PARTNER_NOT_ALLOWED`, 503 `KDD_UNAVAILABLE` | No | Check credentials, environment and integration permissions. |
| No data (business result) | `status` `no_match`, 404 `SID_NOT_FOUND`, empty `matched_segment_ids` | Do not repeat the same request | Fall back to non-personalized ads. |
| Temporary, identification side | 429, subscriber authentication errors, `STATE_EXPIRED`, `DCR_UNAVAILABLE`, timeout | Handled by the SDK | The SDK returns `null`. Do not write your own loop around `getSid()`. |
| Temporary, backend side | 429 `RATE_LIMITED`, 500 `INTERNAL_ERROR` from the Segment Matching API | Yes, limited | Exponential backoff, e.g. at most 2–3 attempts. Do not let retries push the ad path past your time budget. |

Backoff example: wait randomly around 100 ms, 300 ms, 900 ms; stop as soon as ad processing time runs low. Do not reopen an identification session as a substitute for a valid `no_match` result.

### VAAA — POST /identify

For both VAAA services the SDK sends JSON to `{{TELCOADS_BASE_URL}}/identify`. TelcoAds uses the mobile IP address of the request. The website supplies no IP field. The SDK adds `X-Gravitee-Api-Key` if an `apiKey` is configured.

```http
POST /identify HTTP/1.1
Host: {{api-host}}
Content-Type: application/json

{
  "site_id": "news.example.vn",
  "client_id": "{{publisher-client-id}}",
  "channel_type": "website"
}
```

All three fields are required strings. `site_id` must be nonempty and cannot contain `~`. The `client_id` must belong to an active Publisher with a VAAA service enabled. The SDK sends `website` by default or `app` for the app channel.

**HTTP 200** returns a `sid` and its expiry. VAAA identification returns `expire_time` (Unix timestamp in seconds). VAAA de-identification returns `ttl` (seconds remaining) as shown below.

```json
{
  "sid": "{{opaque-sid}}",
  "ttl": 300,
  "puid": null,
  "eid": null,
  "error_code": "",
  "error_message": "",
  "request_id": "5d0f6c1e9a3b4c7d8e2f1a0b9c8d7e6f"
}
```

On error the SDK returns `null`. Send the ad request without `sid`.

| HTTP | `error_code` | Cause and action |
|---|---|---|
| 400 | `INVALID_INPUT` | Check JSON, the required fields and the `~` restriction on `site_id`. |
| 401 | `UNAUTHORIZED` | Verify the Publisher ID, account status and VAAA access with TelcoAds. The SDK pauses requests. |
| 404 | `IDENTIFY_FAILED` | The subscriber could not be identified, typically on Wi-Fi or another network. The SDK pauses requests. |
| 503 | `SIGNAL_TIMEOUT`, `OVER_TPS` | VAAA timed out or reached its rate limit. The next regular SDK call can try again. |
| 503 | `KDD_UNAVAILABLE`, `DCR_UNAVAILABLE` | De-identification or segment data is temporarily unavailable. The next regular SDK call can try again. |
| 500 | `INTERNAL_ERROR` | System error. Send `request_id` to TelcoAds if it persists. |

Only HTTP 401 and 404 trigger the `negativeTtlS` pause. During this time `getSid()` resolves to `null` without sending a new request. Do not call it in a retry loop.
