# TelcoAds integration for websites and DSPs

Web SDK **v4.0.0** · Guide 4.0 · 29 Dec 2026 · [Tiếng Việt](integration-guide.md)

Web SDK **v4.0.0** provides a `sid` to include in ad requests. Embed the snippet supplied by Viettel, initialize the SDK with `TelcoAds.init()` and call `TelcoAds.getSid()` to get the code.

The SDK calls a single identification API, `GET /ident`, for all three services: VAAA identification, VAAA de-identification and VTNET de-identification. The TelcoAds server picks the flow from the service Viettel configured for the Publisher, so the integration snippet is the same for all three.

| Role | Task | Section |
|---|---|---|
| Website (Publisher) | Embed the SDK, get a `sid` and pass it to the ad platform | [Website integration](#website-integration-with-the-web-sdk) |
| DSP backend | Use the `sid` to check which target segments the user belongs to | [Backend integration](#backend-integration-with-the-telcoads-api) |
| Systems on v3.0 or v3.1 | Replace the snippet and update DSP matching calls | [Upgrading from v3.0 or v3.1](#upgrading-from-v30-or-v31) |
| Systems on v2.0.1 | Replace the SDK, the snippet and DSP authentication | [Upgrading from v2.0.1](#upgrading-from-web-sdk-v201) |

Quick links · [Testing](#post-integration-checklist) · [Troubleshooting](#when-there-is-no-sid) · [init() options](#init-options) · [CSP](#csp-configuration) · [Identification API](#identification-api--get-ident) · [Common scenarios](#common-scenarios)

## Overview

1. The website calls `TelcoAds.getSid()`. If there is no valid cached value, the SDK calls `GET /ident`.
2. For VAAA services, TelcoAds identifies the subscriber from the mobile-network IP of the request and returns the `sid` in the response.
3. For VTNET de-identification, TelcoAds returns a `sid` immediately if a valid one exists for the same Publisher and access network. Otherwise the SDK opens the carrier authentication gateway in a hidden iframe. It listens for `postMessage` and polls `GET /ident/result` every 1.5 seconds.
4. The SDK returns the `sid` to the website, or `null` if no code is available.
5. The website sends the ad request to the DSP with the `sid` if available. The DSP backend uses the code to match audience segments through `POST /v1/match`.

```mermaid
sequenceDiagram
    participant W as Website
    participant S as Web SDK
    participant T as TelcoAds
    participant D as DSP backend
    W->>S: getSid()
    alt sid in cache
        S-->>W: sid
    else Identification needed
        S->>T: GET /ident
        alt Immediate result
            T-->>S: ident_token and ttl, or error
        else Gateway needed (VTNET only)
            T-->>S: authorize_url and state_id
            S->>S: Open hidden iframe
            T-->>S: Result via postMessage or /ident/result
        end
        S-->>W: sid or null
    end
    W->>D: Ad request, with sid if any
    D->>T: POST /v1/match, JWS-signed
    T-->>D: matched_smg_ids
```

The APIs never return a phone number or other direct identifiers. The `sid` does not contain a phone number or IP address, and Publishers and DSPs cannot derive the subscriber from it.

### How the three services differ

Publishers use the same snippet and the same calls for all three services. This table explains what you will see in DevTools.

| Item | VAAA identification | VAAA de-identification | VTNET de-identification |
|---|---|---|---|
| SDK request | `GET /ident` | `GET /ident` | `GET /ident` |
| First response | `sid` immediately | `sid` immediately | `sid` immediately if a previous one is still valid; otherwise `authorize_url` |
| Next step | None | None | The SDK opens a hidden iframe, receives the result via `postMessage` and polls `/ident/result` every 1.5 seconds |
| Not identified | 404 `IDENTIFY_FAILED` | 404 `IDENTIFY_FAILED` | 200, `status` is `no_match` |
| `sid` lifetime | 300 seconds | 60 to 86,400 seconds, default 300 | 60 to 86,400 seconds, default 300 |
| Extra CSP | None | None | [`frame-src`](#csp-configuration) |

When Viettel changes a Publisher's service, the website does not change its snippet. A stored `sid` is used until it expires; the next identification follows the new service.

## Website integration with the Web SDK

### 1. Get the integration snippet

Viettel sends each Publisher an **integration snippet** containing the SDK script tag and the `TelcoAds.init(...)` call. Before embedding it, check the following.

- The Publisher account is active and Viettel has enabled one service for it.
- The page is served over HTTPS. Use `http://localhost` for development.
- Browsers are Chrome 66, Edge 79, Firefox 58, Safari 12.1 or later.
- If the page uses a Content Security Policy (CSP), it allows the hosts in the [CSP table](#csp-configuration).
- The website and the DSP have agreed on the name of the `sid` field in the ad request. TelcoAds does not define it.

### 2. Embed the SDK and initialize once

Paste the snippet as is and change only `siteId`. The example below shows the structure; take real values from your snippet.

```html
<script src="https://{{cdn-host}}/telcoads-live-sdk.min.js"
        integrity="sha384-{{integrity-value}}"
        crossorigin="anonymous"></script>
<script>
  TelcoAds.init({
    siteId: 'news.example.vn',                                // your website code, no ~
    clientId: '{{publisher-client-id}}',                      // from Viettel, keep as is
    endpoint: 'https://{{api-host}}/telco-ads/vt-ident/ident' // keep as is
  });
</script>
```

- Do not change `src`, `integrity` or `crossorigin`. The browser refuses to run a file that does not match `integrity`.
- Do not add `async` or `defer` to the SDK script tag, because `init()` runs right after it.
- Call `init()` once per page load, before the first `getSid()`.
- Remove any older TelcoAds SDK first. All versions share the global `TelcoAds`.
- When self-hosting, use the [exact release file](../dist/telcoads-live-sdk.min.js) with its [integrity value](../README.en.md#release-file). Do not re-minify it or change line endings. If the file is on a different domain from the page, the server must send `Access-Control-Allow-Origin`.

Never put DSP keys or credentials in website code.

### 3. Attach the sid to the ad request

`getSid()` returns a Promise that resolves to a `sid` string or `null`. It never throws or rejects. `null` is normal for users on Wi-Fi, another network or a VPN, or during a temporary system error. Always send the ad request, with or without a `sid`.

By default the SDK waits up to 15 seconds (`timeoutMs`) for the initial response. VTNET de-identification can take up to 120 additional seconds (`vtnetTimeoutMs`) to receive the gateway result. Set a separate deadline for the ad request.

```js
function getSidWithin(maxWaitMs) {
  if (!window.TelcoAds) return Promise.resolve(null); // SDK file failed to load
  return Promise.race([
    TelcoAds.getSid(),
    new Promise(function (done) { setTimeout(done, maxWaitMs, null); })
  ]);
}

getSidWithin(800).then(function (sid) { // 800 ms is an example
  var adRequest = { /* existing fields */ };
  if (sid) adRequest.telcoSid = sid;    // field name as agreed with the DSP
  sendAdRequest(adRequest);             // always send, even without a sid
});
```

- After the deadline, the ad request goes out without a `sid`. The SDK keeps running and stores the `sid` for the next call.
- Call `TelcoAds.getSid()` once when the page has loaded so a `sid` is ready for the first ad request. The page must have a `<body>` by then.
- Do not write your own retry loop around `getSid()`. The SDK pauses and retries by itself.

### Post-integration checklist

You can use the [sample HTML page](../examples/basic-website/index.html) to test the `sid` step alone. On the integrated website, open the DevTools Console and run `TelcoAds.getSid().then(console.log)`, then `TelcoAdsLive.inspect()`.

| Test | Expected result |
|---|---|
| Phone on Viettel 4G/5G, Wi-Fi off, call `getSid()` | No window appears. Returns a string. `inspect().source` is `GET /ident` |
| Call again while the `sid` is valid | Same `sid`, no network request. `inspect().source` is `cache` |
| Open over Wi-Fi or another network | Returns `null`, ads still run. `inspect().error` is `IDENTIFY_FAILED` or `no_match` |
| Call again right after the previous case | Returns `null` immediately, no network request. `inspect().source` is `nghỉ sau không match` |
| Wrong `clientId` | Returns `null`. `inspect().error` is `UNAUTHORIZED` |

To start over, clear the stored `sid` and reload.

```js
localStorage.removeItem('telcoads:sid');
location.reload();
```

### When there is no sid

When `getSid()` returns `null`, look up `TelcoAdsLive.inspect().error`. The SDK reports some messages in Vietnamese.

| `inspect().error` | Cause and action |
|---|---|
| `IDENTIFY_FAILED`, `no_match` | Subscriber not identified. Check that Wi-Fi and VPN are off and the phone is using Viettel mobile data. |
| `UNAUTHORIZED` | Wrong `clientId`, or the Publisher account is paused or has no service enabled. Check `clientId`. If it is correct, contact Viettel. |
| `INVALID_INPUT` | Invalid parameter, or the page is not HTTPS. A page in a `sandbox` iframe without `allow-same-origin` also gets this error. |
| `Lỗi mạng/CORS: …` (network/CORS error) | Offline, wrong `endpoint`, or CSP is missing `connect-src`. Check the Console. |
| `Quá thời gian chờ` (timeout) | The server did not respond within `timeoutMs`. |
| `VTNET hết thời gian chờ` (VTNET timeout) | The gateway returned no result. Check `frame-src` first. A “Refused to frame” message in the Console indicates that the browser blocked the iframe. |
| Other codes | See the [GET /ident error table](#get-ident-error-codes). |
| No error, `TelcoAds` does not exist | The SDK did not run: wrong `integrity`, CSP missing `script-src`, or an ad blocker. |

When asking for support, send the `request_id` from the `/ident` response. Do not send the `sid` or the full `inspect()` output, which contains it.

## Backend integration with the TelcoAds API

The DSP backend calls `POST /v1/match` for all three services. Each request carries a JWS signed with the DSP's private key. TelcoAds verifies it with the certificate registered for the DSP. The private key never leaves the DSP's servers.

### 1. Prepare the connection

| Item | How to use it |
|---|---|
| `TELCOADS_MATCH_URL` | Segment matching URL for your environment, in the form `https://{{api-host}}/telco-ads/vt-segment/v1/match`. |
| `DSP_CLIENT_ID` | DSP code issued by TelcoAds. Used as `iss` in the JWS and CN in the certificate. Different from the website's `clientId`. |
| Private key `dsp-client.key` | RSA 2048, generated by the DSP. Keep it in a secret manager, never in source code or logs. |
| Certificate `dsp-client.pem` | Signed by TelcoAds from the DSP's certificate signing request (CSR) and registered for the DSP code. |
| Segment catalog | Provided to the DSP by Viettel. |

#### Creating the DSP certificate

1. The DSP creates a private key and CSR on its own server, with its DSP code as the CN.

   ```bash
   openssl req -newkey rsa:2048 -nodes -subj "/CN={{dsp-client-id}}" \
     -keyout dsp-client.key -out {{dsp-client-id}}.csr
   ```

   Send only `{{dsp-client-id}}.csr` to TelcoAds. Never send `dsp-client.key`.

2. TelcoAds signs the CSR, registers the certificate for the DSP code (valid for 365 days) and returns `dsp-client.pem` with `ca.pem`.
3. The DSP checks that the certificate matches the key and was signed by the right CA. No output from `diff` means they match.

   ```bash
   openssl verify -purpose sslclient -CAfile ca.pem dsp-client.pem
   openssl x509 -in dsp-client.pem -noout -subject -enddate
   diff <(openssl x509 -in dsp-client.pem -noout -pubkey) <(openssl pkey -in dsp-client.key -pubout)
   ```

4. The DSP tests the connection by calling the API with any `sid` of the form `a.b.c.d.e`. A 400 `SID_INVALID` means the signature was accepted. A 401 `CALLER_UNAUTHORIZED` means the signature or registration is wrong.

To renew or rotate a key, the DSP sends a new CSR before the old certificate expires. TelcoAds registers both certificates in parallel. The DSP switches to the new key, then asks TelcoAds to remove the old certificate. If the private key may have leaked, ask TelcoAds to lock the DSP code immediately.

### 2. Send the sid and target segments

The DSP backend calls the API when the ad request has a `sid` and the campaign has target segments. Otherwise skip this step. Never call it from a browser.

```http
POST /telco-ads/vt-segment/v1/match HTTP/1.1
Host: {{api-host}}
Content-Type: application/json
Accept: application/json
Authorization: Bearer {{JWS}}

{
  "sid": "{{opaque-sid}}",
  "requested_smg_ids": ["SEG-171", "SEG-172", "SEG-173"]
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `sid` | string | Yes | Unexpired value the website got from `getSid()`. Keep it unchanged. |
| `requested_smg_ids` | array&lt;string&gt; | Yes | Segment codes to match. Non-empty; each code must exist in the segment catalog. |

#### Creating the JWS

Use the compact form `base64url(header).base64url(claims).base64url(signature)`, with no `=` padding.

| Part | Content |
|---|---|
| header | `{"alg":"RS256"}` |
| claims | `{"iss":"{{dsp-client-id}}","aud":"telcoad-match","iat":<now>,"exp":<now+60>,"bh":"<base64url(SHA-256(body))>"}` |
| signature | RSASSA-PKCS1-v1_5 SHA-256 over `base64url(header) + "." + base64url(claims)`, signed with `dsp-client.key` |

- `bh` is the SHA-256 of the exact body bytes sent. Build the body once, hash it, then send those same bytes.
- `exp` is at most 60 seconds after `iat`. Requests are rejected if the DSP server clock is off by more than 30 seconds. Sign each request separately.
- Do not follow redirects (3xx) with the `Authorization` header.
- Do not log the `sid`, JWS or key, or send them to third parties.

### 3. Read the result and choose an ad

On success TelcoAds returns HTTP 200. Read the **`matched_smg_ids`** array.

```json
{
  "matched_smg_ids": ["SEG-172"],
  "error_code": "SUCCESS",
  "error_message": "",
  "request_id": "5d0f6c1e9a3b4c7d8e2f1a0b9c8d7e6f"
}
```

An empty `matched_smg_ids` is a valid result: the user is in none of the requested segments. Continue ad selection without them.

### Error handling and retries

Handle errors by `error_code`. The `error_message` text may change without notice.

| HTTP | `error_code` | Common cause | Action |
|---|---|---|---|
| 400 | `INVALID_INPUT` | Invalid JSON, missing `sid` or `requested_smg_ids`, or a malformed or unknown segment code. | Fix the request; do not resend the same data. |
| 400 | `SID_INVALID` | A de-identification `sid` is malformed or has been altered. | Do not resend. |
| 401 | `CALLER_UNAUTHORIZED` | Missing or invalid JWS, wrong `iss`, `aud` or `bh`, clock skew, unregistered or expired certificate, or locked DSP code. | Check key, certificate and server clock. Do not resend. |
| 401 | `UNAUTHORIZED` | A VAAA identification `sid` is invalid or has been altered. | Do not resend. |
| 403 | `CALLER_UNAUTHORIZED` | The code is registered but lacks the DSP role. | Contact TelcoAds. |
| 404 or 401 | `SID_NOT_FOUND` | The `sid` has expired: 404 for de-identification services, 401 for VAAA identification. | Skip matching. |
| 404 | `HASHID_NOT_FOUND` | VAAA identification: no data remains for this `sid`. | Skip matching. |
| 429 | `RATE_LIMITED` | DSP call limit exceeded. | Limited retries with increasing delay. |
| 500 | `INTERNAL_ERROR` | System error, or the segment data system is temporarily unavailable. | Limited retries. If still failing, use the non-personalized path. |

Retry only `RATE_LIMITED` and `INTERNAL_ERROR`, at most 2 to 3 times, with random delays around 100, 300 and 900 ms. Stop as soon as little time is left for the ad.

## Upgrading from v3.0 or v3.1

| Item | v3.0, v3.1 | v4.0 |
|---|---|---|
| SDK file | `telcoads-live-sdk.min.js` | Same file name, new content, new `integrity` |
| `mode`, `numberSource`, `partnerId` | Select the identification flow | Removed. Ignored if still present |
| `endpoint` | Ends in `/identify` or `/ident` | Ends in `/ident`. The SDK converts `/identify` |
| API called by the SDK | `POST /identify` or `GET /ident`, per snippet | `GET /ident` only |
| VAAA response | `sid` with `ttl` or `expire_time` | `ident_token` with `ttl` |
| `negativeTtlS` | VAAA services only (from v3.1) | All three services |
| `inspect().source` | `POST /identify (VAAA)`, `GET /ident (VTNET)` | `GET /ident` |
| When the service changes | New snippet required | Nothing to change |
| `getSid()`, attaching the `sid`, CSP | — | Unchanged |

**Website**

1. Get the new integration snippet from your TelcoAds contact.
2. Replace the whole old SDK script tag and `init()` block. Keep your current `siteId`.
3. [Re-test on the website](#post-integration-checklist).

If you do not want to change `init()` yet, replacing `src` and `integrity` is enough. Do not replace the file while keeping the old `integrity`, or the browser will block the SDK. On the first run after upgrading, the SDK drops the `sid` stored by the old version and identifies once more.

Pages that have not upgraded keep working with the old SDK as long as the Publisher's service does not change.

**DSP backend**

DSPs calling `POST /api/v1/matching/deidentified` over mTLS move to `POST /v1/match`. Agree on the switch date with your TelcoAds contact.

| Item | `/api/v1/matching/deidentified` | `/v1/match` |
|---|---|---|
| Authentication | mTLS, `X-Client-Id`, `X-Client-Secret` | [JWS signature](#creating-the-jws) in the `Authorization` header |
| Segments sent | `segment_ids` | `requested_smg_ids` |
| Segments matched | `data.matched_segment_ids` | `matched_smg_ids` |

1. Complete the [DSP certificate process](#creating-the-dsp-certificate).
2. Sign each request with a JWS and rename the fields as shown above.
3. Test both a match and an empty array.

## Upgrading from Web SDK v2.0.1

| Item | v2.0.1 | v4.0 |
|---|---|---|
| SDK file | `telcoads-sdk-v2.min.js` | `telcoads-live-sdk.min.js`; URL and `integrity` in the snippet |
| Required options | `siteId`, `clientId`; `identUrl` optional | `siteId`, `clientId`, `endpoint` |
| Authentication timeout | `authTimeoutMs`, default 8,000 ms | `vtnetTimeoutMs`, default 120,000 ms |
| `debug` | Available | Removed. Use `TelcoAdsLive.inspect()` |
| Expiry in the result | `expire_time` (Unix seconds) | `ttl` (seconds remaining) |
| `sid` lifetime | Fixed at 300 seconds | [Per service](#how-the-three-services-differ). The SDK tracks expiry using `ttl`. |
| Segment matching (DSP) | `POST /v1/match`, Basic Auth | `POST /v1/match`, [JWS signature](#creating-the-jws) |
| Segment catalog (DSP) | `GET /v1/segments` | Provided to the DSP by Viettel |

1. Remove the `telcoads-sdk-v2.min.js` script tag and the old `init()` block.
2. Follow [Website integration](#website-integration-with-the-web-sdk) and check your [CSP](#csp-configuration).
3. Ask the DSP to complete the [certificate process](#creating-the-dsp-certificate) and sign requests with a JWS.

## SDK configuration reference

### `init()` options

Only the first three options are required. Leave the others at their defaults unless Viettel asks you to change them.

| Option | Required | Default | Description |
|---|---|---|---|
| `siteId` | Yes | — | Your own website code. Must not contain `~`. |
| `clientId` | Yes | — | Publisher code issued by Viettel. Keep as is. |
| `endpoint` | Yes | — | HTTPS identification URL ending in `/ident`. Keep as is. `http://localhost` is for development only. |
| `channelType` | No | `website` | `website` or `app` (page opened in an app WebView). |
| `timeoutMs` | No | `15000` | Time limit for the `/ident` request, in ms. |
| `negativeTtlS` | No | `60` | Seconds the SDK pauses after a failed identification (404, 401 or `no_match`). Applies to all three services. |
| `vtnetTimeoutMs` | No | `120000` | VTNET de-identification only. Time limit for the gateway result, in ms. |
| `popup` | No | `false` | VTNET de-identification only. `false` opens the gateway in a hidden iframe. `true` opens a pop-up; call `getSid()` from a user click. |
| `onAuthUrl` | No | — | Only with `popup: true`. Function that receives the gateway URL when the pop-up is blocked. |
| `apiKey` | No | — | API Gateway plan key, only when issued by Viettel. Public value, not a password. |

`init()` throws `TypeError` when a required option is missing, `endpoint` is not https or does not end in `/ident` (or `/identify`), `siteId` contains `~`, or `channelType` is not `website` or `app`. If configuration is dynamic, wrap `init()` in `try/catch`.

### CSP configuration

Only needed if the website uses CSP.

| Directive | Value | Purpose |
|---|---|---|
| `script-src` | Host serving the SDK file, or `'self'` when self-hosting | Loads the SDK. The `init()` block is inline, so add a nonce or hash, or move it to your own `.js` file |
| `connect-src` | TelcoAds identification server (the `endpoint` domain) | Calls `/ident` and `/ident/result` |
| `frame-src` | Carrier gateway (provided by Viettel per environment) and TelcoAds identification server | Hidden iframe; only needed for VTNET de-identification |

```
Content-Security-Policy:
  script-src 'self' https://{{cdn-host}} 'nonce-{{page-nonce}}';
  connect-src 'self' https://{{api-host}};
  frame-src https://{{auth-host}} https://{{api-host}};
```

We recommend adding `frame-src` from the start so nothing changes if the service moves to VTNET de-identification. Without it, the iframe is blocked and `getSid()` returns `null` only after `vtnetTimeoutMs`.

### SDK behavior

- **Storage.** The SDK stores the `sid` in `localStorage` under `telcoads:sid` and reuses it across pages on the same domain. It stops using a `sid` 5 seconds before expiry, then identifies again. Changing `siteId`, `clientId`, `endpoint`, `channelType` or `apiKey` discards the old `sid`. If the browser blocks `localStorage`, the SDK keeps the `sid` in page memory only.
- **Concurrent calls.** Several ad slots calling `getSid()` at once share one identification.
- **Pause after a failed identification.** After 404, 401 or `no_match`, the SDK pauses for `negativeTtlS` seconds and returns `null` immediately. Reloading the page retries. 429, 5xx, network errors and timeouts do not start a pause.
- **HTTPS.** For VTNET de-identification, the server rejects (400) `http://` pages, except `http://localhost`.
- **Security.** Send the `sid` only to contracted Adtech partners and DSPs. Do not write it to public logs.

## Identification API — GET /ident

The SDK calls this API automatically. Compare the request in DevTools with the example below when testing or troubleshooting. The server picks the flow from the `client_id` configuration. The IP address comes from the connection; the page cannot supply one.

```
GET {{TELCOADS_BASE_URL}}/ident?site_id={{site-id}}&client_id={{publisher-client-id}}&nonce={{nonce}}&channel_type=website
```

| Header | Required | Description |
|---|---|---|
| `Origin` | Yes, set by the browser | Origin of the page calling the SDK. VTNET de-identification requires HTTPS and sends results back only to this origin. |
| `X-Gravitee-Api-Key` | When issued by Viettel | API Gateway plan key. Sent by the SDK when `apiKey` is set. |

| Query parameter | Required | Validation | Description |
|---|---|---|---|
| `site_id` | Yes | Not empty, no `~` | Publisher website code. |
| `client_id` | Yes | Active Publisher account with one service enabled | Publisher ID issued by TelcoAds. |
| `nonce` | Yes | Exactly 24 hexadecimal characters | The SDK generates a random value per request to match the result to the session. VAAA services echo it back without checking it. |
| `channel_type` | No | `website` or `app` | Access channel. Defaults to `website`. |

### Success response — 200 OK

Every response has the header `Cache-Control: no-store`.

**Form 1 — The response contains `status`.** The result is available immediately. When `status` is `ok`, the SDK reads the `sid` from `ident_token`. Both VAAA services always return this form. VTNET de-identification returns it when a previous `sid` is still valid or the subscriber is already known to be unidentifiable.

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

| Field | Type | Description |
|---|---|---|
| `source` | string | Always `telcoad-ident`. |
| `status` | string | `ok`: identified. `no_match`: not identified, VTNET de-identification only. `error`: processing error, see `error_code`. `pending`: only from `/ident/result`. |
| `ident_token` | string | Only when `status = ok`. This is the `sid`. |
| `ttl` | integer | Only when `status = ok`. Seconds the `sid` remains valid when returned. |
| `nonce` | string | The `nonce` the SDK sent. |
| `error_code`, `error_message` | string | Empty strings when there is no error. |
| `request_id` | string | Trace ID; include it when asking TelcoAds for support. |

**Form 2 — The response has no `status` field.** The SDK opens the gateway at `authorize_url` to complete authentication. VTNET de-identification only.

```json
{
  "authorize_url": "https://{{auth-host}}/...",
  "state_id": "{{state-id}}",
  "expire_in": 120,
  "error_code": "",
  "error_message": "",
  "request_id": "7bfaae7e8e67f34a71a8b7250c999f78"
}
```

| Field | Type | Description |
|---|---|---|
| `authorize_url` | string | Gateway URL for the SDK to open in a hidden iframe. Single use, open immediately. |
| `state_id` | string | Identification session ID, used with `GET /ident/result`. |
| `expire_in` | integer | Seconds the session remains valid (120). |

When the gateway finishes, TelcoAds sends an object with the form 1 structure to the Publisher page via `postMessage`. The SDK accepts messages only from the TelcoAds server and with the right `nonce`.

### GET /ident error codes

In every case below `getSid()` returns `null` and the website sends the ad request without a `sid`.

| HTTP | `error_code` | Common cause | Action |
|---|---|---|---|
| 400 | `INVALID_INPUT` | Missing `site_id` or one containing `~`, or invalid `channel_type`. VTNET de-identification only: malformed `nonce` or a page served without HTTPS. | Check the configuration before retrying. |
| 401 | `UNAUTHORIZED` | Missing or invalid `client_id`, not a Publisher, suspended account or no service enabled. | Check `clientId` and contact Viettel. The SDK pauses for `negativeTtlS` seconds. |
| 404 | `IDENTIFY_FAILED` | VAAA services: the subscriber could not be identified, typically on Wi-Fi or another network. | Not an error. The SDK pauses for `negativeTtlS` seconds. |
| 404 | `VTNET_DISABLED` | The VTNET flow is not enabled in this environment. | Contact Viettel. |
| 429 | `RATE_LIMIT_EXCEEDED` | VTNET authentication limit exceeded. | The SDK retries on the next call. |
| 500 | `INTERNAL_ERROR` | System error. | The SDK retries on the next call. If it persists, send the `request_id` to Viettel. |
| 503 | `SIGNAL_TIMEOUT`, `OVER_TPS` | VAAA services: the identification source is slow or overloaded. | The SDK retries on the next call. |
| 503 | `DCR_UNAVAILABLE` | VAAA de-identification: segment data system temporarily unavailable. | The SDK retries on the next call. |
| 503 | `KDD_UNAVAILABLE` | The Publisher's de-identification service is not ready or has been revoked. | Contact Viettel. |

For VTNET de-identification, if authentication fails, the result sent to the page contains `status = error`. Check `error_code` for details.

| `error_code` | Common cause |
|---|---|
| `VTNET_TIMEOUT`, `VTNET_AUTH_FAILED`, `VTNET_BAD_RESPONSE` | The gateway was slow, refused, or returned invalid data. |
| `DCR_UNAVAILABLE` | Segment data system temporarily unavailable. |
| `STATE_INVALID` | The access network or partner configuration changed after the session was opened. |
| `KDD_UNAVAILABLE`, `INVALID_INPUT`, `INTERNAL_ERROR` | Service not ready, incomplete authentication response, or system error. |

### Fallback result — GET /ident/result

The SDK uses this fallback if the page does not receive `postMessage`. It applies to VTNET de-identification only. The result remains available for 60 seconds and can be read only once, using the same origin and `nonce` that opened the session.

```
GET {{TELCOADS_BASE_URL}}/ident/result?state_id={{state-id}}&nonce={{nonce}}&channel_type=website
```

The response has the form 1 structure above. `status` can also be `pending`: no result yet, ask again later. When `status = error`, the HTTP code is the matching error code and the body is still the result object. On an HTTP error at this step, the SDK keeps polling until it gets a result or `vtnetTimeoutMs` expires.

| HTTP | `error_code` | Cause |
|---|---|---|
| 400 | `INVALID_INPUT` | Malformed `state_id` or `nonce`, or no valid Origin. |
| 400 | `STATE_INVALID` | Called from another origin, or `nonce` differs from the session. |
| 400 | `STATE_EXPIRED` | Session expired or result already read. |

## Identification API — POST /identify

This API supports websites that still use SDK v3.1 with a VAAA service. SDK v4.0.0 does not call it. New integrations use `GET /ident`.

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

An HTTP 200 response includes a `sid` and its expiry. VAAA de-identification returns the remaining lifetime in seconds (`ttl`). VAAA identification returns the expiry time as a Unix timestamp in seconds (`expire_time`). Both `puid` and `eid` are always `null`. Error codes match the VAAA rows in the [GET /ident error table](#get-ident-error-codes). Calls for a Publisher on VTNET de-identification are rejected.

## Common scenarios

**Which service is in use.** The website does not need to know which service the Publisher uses. If the page has a [CSP](#csp-configuration), just add `frame-src`.

**Testing on a computer.** A Wi-Fi or wired connection often returns `null`. Test on a phone using Viettel 4G/5G.

**A `null` result after switching from Wi-Fi to 4G.** The SDK may still be in its 60-second pause. Reload the page and try again.

**Authentication in the browser.** The gateway runs in a hidden iframe unless you set `popup: true`.

**Multiple ad requests.** The SDK reuses a valid `sid` across pages on the same domain. Subdomains store it separately.

**Page performance.** Render the page without waiting for `getSid()` and set a deadline for each ad request.

**Integration in a WebView.** Use an HTTPS page with JavaScript and DOM storage enabled. Set `channelType: 'app'`. Pages opened from local files (`file://`) do not work with VTNET de-identification.

**Calling the API.** Use the SDK instead of calling `GET /ident` directly. The SDK manages the iframe, validates message origins, caches the `sid` and limits requests.
