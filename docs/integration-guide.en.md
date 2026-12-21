# TelcoAds integration for websites and DSPs

Web SDK **v3.1.0** · Guide 3.2 · 21 Dec 2026 · [Tiếng Việt](integration-guide.md)

Web SDK **v3.1.0** gives the website a `sid` to include in ad requests. Each Publisher registers one service with Viettel. The service determines how the SDK obtains the `sid` and which matching API the demand-side platform (DSP) calls.

The main service is **VAAA de-identification**. VTNET de-identification is optional and covered in [its own section](#vtnet-de-identification-optional).

| Role | Task | Section |
|---|---|---|
| Website (Publisher) | Embed the SDK, get a `sid` and pass it to the ad platform | [Website integration](#website-integration-with-the-web-sdk) |
| DSP backend | Use the `sid` to check which target segments the user belongs to | [Backend integration](#backend-integration-with-the-telcoads-api) |
| Systems on v2.0.1 or v3.0 | Check configuration and matching API | [Upgrading](#upgrading-from-v30) |

Quick links · [Testing](#post-integration-checklist) · [Troubleshooting](#when-there-is-no-sid) · [SDK configuration](#sdk-configuration-reference) · [Identification API](#identification-api--post-identify)

## Overview

| Registered service | SDK configuration | SDK request | DSP matching API |
|---|---|---|---|
| **VAAA de-identification** (main service) | `mode: 'kdd'`, `numberSource: 'vaaa'` | `POST /identify` | `POST /api/v1/matching/deidentified` |
| VAAA identification | `mode: 'vaaa'` | `POST /identify` | `POST /v1/match` |
| VTNET de-identification (optional) | `mode: 'kdd'`, `numberSource: 'vtnet'` | `GET /ident` | `POST /api/v1/matching/deidentified` |

With VAAA, TelcoAds identifies the subscriber from the mobile-network IP of the request. The SDK calls [POST /identify](#identification-api--post-identify) once and never opens an authentication gateway.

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
        S->>T: POST /identify
        T-->>S: sid and ttl, or error
        S-->>W: sid or null
    end
    W->>D: Ad request, with sid if any
    D->>T: POST /api/v1/matching/deidentified
    T-->>D: matched_segment_ids
```

**Example with a de-identification service.** A campaign targets three segments: `SEG-1001`, `SEG-1002` and `SEG-1003`.

1. **The website** calls `TelcoAds.getSid()`. If it gets a `sid` string, it attaches it to the ad request sent to the DSP.
2. **The DSP backend** sends the `sid` and the three target segment codes to TelcoAds.
3. **TelcoAds** returns `["SEG-1003"]` if only the third segment matches and is active. The DSP uses this result to choose an ad.

Both de-identification services return a token with the segment set and expiry encrypted inside. VAAA identification returns an identifier. The website passes the `sid` string to the DSP unchanged. The APIs never return a phone number.

**No `sid`**: the website sends the ad request without `sid`. The DSP skips segment matching and serves non-personalized ads. **`sid` present, empty match list**: matching succeeded and the user is in none of the target segments. Neither case is retried for the same ad request.

## Website integration with the Web SDK

### 1. Register and get the integration snippet

Send your TelcoAds contact the list of domains that will embed the SDK, including `www`, subdomains and staging. Viettel registers the domains, issues `clientId` and `siteId`, and sends back the **integration snippet** for the right service and environment. The snippet contains the SDK script tag and the `TelcoAds.init(...)` call.

Before embedding it, check three things.

- The page is served over HTTPS. For local development you may use `http://localhost`. Do not open the HTML file directly via `file://`.
- If the page uses a Content Security Policy (CSP), allow the hosts in the [CSP table](#csp-configuration).
- Agree with the DSP on the name and position of the `sid` field in the ad request. TelcoAds does not define it.

### 2. Embed the SDK and initialize once

Paste the integration snippet before the code that calls the SDK, for example just before `</body>`. The SDK is a single JavaScript file with no dependencies and no build step. If you pasted the integration snippet, **do not also paste the example below**.

The example below uses **VAAA de-identification**. Replace the whole block with the snippet Viettel sends to get the right service and environment.

```html
<script src="https://{{cdn-host}}/telcoads-live-sdk.min.js"
        integrity="sha384-{{integrity-value}}"
        crossorigin="anonymous"></script>
<script>
  TelcoAds.init({
    mode: 'kdd',
    numberSource: 'vaaa',
    partnerId: '{{data-vendor-id}}',
    siteId: '{{site-id}}',
    clientId: '{{publisher-client-id}}',
    endpoint: 'https://{{api-host}}/identify'
  });
</script>
```

- `clientId` identifies the Publisher. `siteId` distinguishes each of its websites, such as a news site and a sports site. Do not use `~` in `siteId`.
- Keep `mode`, `numberSource`, `partnerId` (Data Vendor code) and `endpoint` as in the integration snippet. Snippets for the other two services differ only in these fields; see the [service table](#overview).
- If you self-host the SDK, use the [exact release file](../dist/telcoads-live-sdk.min.js) and keep its `integrity` value so the browser can verify the file.

DSP credentials belong on the backend only. Never put DSP secrets or certificates in website code.

### 3. Attach the sid to the ad request

`getSid()` returns a Promise that resolves to a string or `null`. The SDK does not send ad requests to the DSP.

The example below assumes the DSP reads a top-level `sid` field. The website waits at most **200 ms** before sending the ad request. This value is illustrative; choose a limit that suits your system.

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
    // SDK failed to load. Still send the ad request below.
  }
  return sendAdRequest(request);
}

requestAd('banner-top');
```

Replace `sendAdRequest` with your existing ad request function and the structure your DSP requires. Build a new request each time so an old `sid` is never resent.

| Result when the request is sent | Data sent to the DSP in the example |
|---|---|
| `sid` arrived in time | `{"slotId":"banner-top","sid":"{{opaque-sid}}"}` |
| SDK returned `null`, was too slow or failed to load | `{"slotId":"banner-top"}` |

After 200 ms the website stops waiting. The SDK keeps running and caches the `sid` for the next request. Do not resend the ad request when the `sid` arrives late. Call `getSid()` early, once the page has a `<body>`, to improve the chance of having a `sid` in time. Never block page rendering while waiting.

### Post-integration checklist

You can use the [sample HTML page](../examples/basic-website/index.html) to test the `sid` step alone. Replace the sample configuration with your integration snippet and open the page over HTTPS. To test the full ad request, open **DevTools → Network** on the integrated website and inspect the request sent to the DSP.

TelcoAds identifies Viettel mobile subscribers using Viettel mobile data in Vietnam. When switching networks to test, clear the stored `sid` on the **test page** and reload. Otherwise the SDK may return the old `sid` without a network call. Reloading also clears the pause after a 401 or 404 error.

```js
localStorage.removeItem('telcoads:sid');
location.reload();
```

| Test | What to check |
|---|---|
| Use Viettel 4G/5G in Vietnam, Wi-Fi off, stored `sid` cleared | Network shows exactly one `POST /identify` returning HTTP 200 with a `sid`. If it arrives in time, the ad request carries the `sid`. |
| Call `getSid()` again on the same page while the `sid` is cached | Same `sid`, no new identification request. `inspect().source` is `cache`. |
| Clear the `sid` and test over Wi-Fi or another network | `POST /identify` returns HTTP 404 `IDENTIFY_FAILED`. `getSid()` returns `null`. The website still sends the ad request without `sid`. |
| Call `getSid()` right after a 404 on the same page | No new request during the `negativeTtlS` pause (default 60 seconds). `getSid()` returns `null` immediately. |
| Simulate a network slower than the website's time limit | Each ad slot sends one request for this impression, even if the `sid` arrives later. |

### When there is no sid

After `getSid()` completes, run this in the Console to see the last result without printing the user's `sid`.

```js
const { source, status, body, error } = TelcoAdsLive.inspect();
console.table({ source, httpStatus: status,
                error, requestId: body?.request_id });
```

| Symptom | What to do |
|---|---|
| `TelcoAds is not defined` | Check script order, the file URL, `integrity` and CSP errors in the Console. |
| `init()` throws `TypeError` | Compare the [init() options](#init-options) with the integration snippet. If configuration is dynamic, wrap `init()` in `try/catch` so a configuration error does not stop ad code. |
| `source` is `cache` | The SDK reused a stored `sid`. HTTP fields come from the previous call. |
| `error` is `ORIGIN_KHONG_HOP_LE` | The page is not served over HTTPS. Use `http://localhost` for development. |
| HTTP 401, `UNAUTHORIZED` | Check the Publisher `clientId`, the environment and whether the service is active. |
| HTTP 404, `IDENTIFY_FAILED` | The subscriber could not be identified, usually Wi-Fi or another network. Send the ad request without `sid`. |
| `source` is `nghỉ sau không match` | The SDK is in its pause after HTTP 401 or 404. Check `status` and `error` of the previous call, or reload to retry. |
| HTTP 503 | The VAAA source or the de-identification service is temporarily unavailable. The SDK retries on the next call. |
| Network error, timeout or other errors | See the [error table](#post-identify-error-codes). Do not write your own retry loop around `getSid()`. |

For VTNET de-identification, also see [VTNET troubleshooting](#vtnet-troubleshooting).

When asking for support, send your TelcoAds contact the `request_id` of the failed request if available. It is in the response in the Network tab or in `body.request_id`. Do not send the full `inspect()` output, which contains the `sid` and integration settings.

## Backend integration with the TelcoAds API

Both de-identification services, via VAAA or VTNET, use the same `POST /api/v1/matching/deidentified`. The steps below apply to both.

**VAAA identification** uses `POST /v1/match` as described in the `/v1/match` API documentation provided by Viettel. DSPs already using it keep their current configuration.

### 1. Prepare the connection

The DSP backend needs the following from Viettel. Use one environment for the whole configuration. `DSP_CLIENT_ID` and the website `clientId` are different codes.

| Item | How to use it |
|---|---|
| `TELCOADS_DCR_BASE_URL` | HTTPS address of the segment matching (DCR) service, without a trailing `/`. |
| `DSP_CLIENT_ID` and `DSP_CLIENT_SECRET` | Sent in the two headers below. Keep the secret in a secret manager. |
| Client certificate issued or signed by TelcoAds, and private key | Configure on the backend HTTP client for mutual TLS (mTLS). |
| Segment catalog | Provided through the DCR channel. Pick the campaign's target codes from it. |

Never put secrets in URLs, source code or logs. Do not log the `sid` or send it to third-party analytics.

### 2. Send the sid and target segments

The DSP backend calls the matching API over mTLS when the ad request has a `sid` and the campaign has target segments. Otherwise skip this step. Replace values in `{{...}}` with real values.

```http
POST /api/v1/matching/deidentified HTTP/1.1
Host: {{dcr-host}}
X-Client-Id: {{dsp-client-id}}
X-Client-Secret: {{dsp-client-secret}}
Content-Type: application/json
Accept: application/json

{
  "sid": "{{opaque-sid}}",
  "segment_ids": ["SEG-1001", "SEG-1002", "SEG-1003"]
}
```

Send UTF-8 JSON to `{{TELCOADS_DCR_BASE_URL}}/api/v1/matching/deidentified`. Both fields are required.

- `sid` is the unexpired string passed on by the website. Keep the value from `getSid()` unchanged.
- `segment_ids` is a non-empty array of strings. Each code has the form `SEG-n` and must exist in the catalog. The three codes above are illustrative.

### 3. Read the result and choose an ad

On success TelcoAds returns HTTP 200 and `success: true`. Read the **`data.matched_segment_ids`** array. Each code in it is in the `sid`, in your list and active.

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

With this result the DSP uses only `SEG-1003` when evaluating campaign conditions. `server_time` is when the server processed the request.

| Result | How the DSP handles it |
|---|---|
| `success: true`, codes matched | Evaluate the matched segments against campaign conditions. |
| `success: true`, empty array `[]` | No target segment matched. Continue ad selection without them. |
| `success: false` | No `data` in the response. Handle by `error_code` in the table below, not by the `error_message` text. |

### Error handling and retries

| HTTP | `error_code` | Common cause | Action |
|---|---|---|---|
| 400 | `INVALID_INPUT` | Invalid JSON, missing data, or a malformed or unknown segment code. | Fix the request; do not resend the same data. |
| 400 | `SID_INVALID` | `sid` is malformed or has been tampered with. | Do not resend. |
| 401 / 403 | `CALLER_UNAUTHORIZED` | Wrong credentials, certificate mismatch or account without the DSP role. | Check DSP code, secret, certificate and environment. Do not resend. |
| 403 | `PARTNER_NOT_ALLOWED` | The partner in the `sid` is inactive, or the DSP may not match for this partner. | Do not resend. Contact TelcoAds. |
| 404 | `SID_NOT_FOUND` | The `sid` has expired. | Skip matching. Do not resend the old `sid`. |
| 429 | `RATE_LIMITED` | DSP call limit exceeded. | Limited retries with increasing delay. |
| 500 | `INTERNAL_ERROR` | System error. | Limited retries with increasing delay. If still failing, use the non-personalized path. |

Retry only `RATE_LIMITED` and `INTERNAL_ERROR`, and only while there is enough time left for the ad. For example, retry at most three times with delays around 100, 300 and 900 ms plus random jitter. If time is running out, stop and continue with non-personalized ads.

## Upgrading from v3.0

v3.0 snippets with `mode: 'kdd'` and no `numberSource` still use VTNET. To move to VAAA de-identification, ask your TelcoAds contact for a new snippet with `numberSource: 'vaaa'` and replace the whole old snippet. The DSP keeps `POST /api/v1/matching/deidentified`; no API change is needed. When self-hosting, also update the [file and integrity value](../README.en.md#release-file).

## Upgrading from Web SDK v2.0.1

1. **Website**: get a new integration snippet from your TelcoAds contact. Remove both `telcoads-sdk-v2.min.js` and the old `init()` before embedding `telcoads-live-sdk.min.js`. Both versions use the global `TelcoAds`.
2. Keep `TelcoAds.getSid()`. Use `endpoint` instead of `identUrl`; drop `debug` and `authTimeoutMs`. VAAA uses `negativeTtlS` as in v2.
3. **DSP**: move to the [DCR API over mTLS](#backend-integration-with-the-telcoads-api) for de-identification services and get the segment catalog through the DCR channel. VAAA identification keeps `POST /v1/match`.
4. Check CSP and [re-test on the website](#post-integration-checklist). Confirm the DSP receives the new `sid` and handles both matched codes and an empty array.

## SDK configuration reference

### `init()` options

| Option | Required | Default | Description |
|---|---|---|---|
| `siteId` | Yes | — | Website code. Must not contain `~`. |
| `clientId` | Yes | — | Publisher code issued by TelcoAds. A wrong or inactive value returns `401`. |
| `endpoint` | Yes | — | HTTPS URL ending in `/ident` or `/identify`. The SDK picks the path for the service on the same host. |
| `mode`, `numberSource`, `partnerId` | Per snippet | — | Keep the [per-service configuration](#overview). |
| `channelType` | No | `website` | `website` or `app`. |
| `timeoutMs` | No | `15000` | Time limit for the identification request, in ms. |
| `negativeTtlS` | No | `60` | VAAA only. Seconds to pause requests after HTTP 401 or 404. |
| `apiKey` | No | — | API Gateway plan key issued by Viettel (if any). Public value, not a password. |
| `vtnetTimeoutMs`, `popup`, `onAuthUrl` | No | — | VTNET only; see [VTNET configuration](#vtnet-configuration). |

### CSP configuration

If the website uses CSP, add the hosts Viettel provides for your environment to these directives.

| Directive | Hosts to allow |
|---|---|
| `script-src` | Where the SDK file is loaded from |
| `connect-src` | TelcoAds identification server |

VTNET de-identification also needs `frame-src`; see [VTNET configuration](#vtnet-configuration).

### SDK behavior

- The SDK keeps the `sid` in page memory and in `localStorage` under `telcoads:sid`. If the browser blocks storage, the SDK still uses page memory.
- Viettel sets the `sid` lifetime per Publisher, from 60 to 86,400 seconds, default 300. The SDK uses `ttl` or `expire_time` and stops using a cached `sid` 5 seconds before expiry. The next call requests a new one when needed.
- Before reusing a stored `sid`, the SDK checks website, Publisher, identification URL, channel, source (VAAA or VTNET) and API key. Several ad slots calling at the same time on one page share one identification.
- With VAAA, after HTTP 401 or 404 the SDK returns `null` immediately during the `negativeTtlS` pause. The pause lives in page memory only; a reload retries. 503 and network errors do not start a pause.

## Identification API — POST /identify

The SDK calls this API for both VAAA services. The details below help partners verify their integration and investigate incidents.

TelcoAds identifies the subscriber from the mobile-network IP of the request. The website does not send an IP field.

### Endpoint

```
POST {{TELCOADS_BASE_URL}}/identify
```

`{{TELCOADS_BASE_URL}}` is the identification server in the integration snippet's `endpoint`, without the trailing `/identify` or `/ident`. For example, if `endpoint` is `https://{{api-host}}/identify`, then `{{TELCOADS_BASE_URL}}` is `https://{{api-host}}`.

### Headers

| Name | Required | Description |
|---|---|---|
| `Content-Type` | Yes | `application/json`. Set by the SDK. |
| `X-Gravitee-Api-Key` | When issued by Viettel | API Gateway plan key. Sent by the SDK when `apiKey` is set. |

### Body

| Field | Type | Required | Validation | Description |
|---|---|---|---|---|
| `site_id` | string | Yes | Not empty. No `~` | Publisher website code, from `siteId`. |
| `client_id` | string | Yes | Active Publisher with a VAAA service enabled | Publisher code, from `clientId`. |
| `channel_type` | string | Yes | `website` or `app` | Access channel, from `channelType` (default `website`). |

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

### Success response — 200 OK

| Field | Type | Description |
|---|---|---|
| `sid` | string | Value sent with the ad request. For de-identification it holds the segment set and expiry, encrypted. |
| `ttl` | integer | VAAA de-identification. Seconds the `sid` remains valid, up to the Publisher's configured lifetime (default 300). |
| `expire_time` | integer | VAAA identification. Expiry time in Unix seconds. |
| `puid`, `eid` | — | Websites do not need to read these. The SDK uses only `sid` and the expiry. |
| `error_code`, `error_message` | string | Empty strings on success. |
| `request_id` | string | Trace ID of the request; include it when asking TelcoAds for support. |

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

### POST /identify error codes

The identification server returns errors as JSON, as in the example below. On any error the SDK returns `null`. The website still sends the ad request without `sid`.

```json
{
  "error_code": "INVALID_INPUT",
  "error_message": "Dữ liệu đầu vào không hợp lệ",
  "request_id": "04622c5a1a2c427783c100e6e77ea65c"
}
```

| HTTP | `error_code` | Common cause | SDK behavior |
|---|---|---|---|
| 400 | `INVALID_INPUT` | Invalid JSON, missing required field, or `site_id` contains `~`. | Returns `null`. Fix the integration; do not resend the same data. |
| 401 | `UNAUTHORIZED` | `client_id` does not exist, is inactive or lacks VAAA access. | Returns `null` and pauses for `negativeTtlS` seconds. Check `clientId` and environment. |
| 404 | `IDENTIFY_FAILED` | Subscriber not identified, usually Wi-Fi or another network. | Returns `null` and pauses for `negativeTtlS` seconds. |
| 503 | `SIGNAL_TIMEOUT`, `OVER_TPS` | The VAAA source is slow or over its rate limit. | Returns `null`. Retries on the next call. |
| 503 | `KDD_UNAVAILABLE`, `DCR_UNAVAILABLE` | De-identification or segment data temporarily unavailable. | Returns `null`. Retries on the next call. |
| 500 | `INTERNAL_ERROR` | System error. | Returns `null`. If it persists, send the `request_id` to TelcoAds. |

Only HTTP 401 and 404 start the `negativeTtlS` pause. During the pause `getSid()` returns `null` immediately and sends no request. Do not poll for a `sid`.

## VTNET de-identification (optional)

This is an optional service that Viettel enables at each Publisher's request. On the DSP side it uses the same `POST /api/v1/matching/deidentified` as VAAA de-identification. On the website side it differs as follows.

### VTNET configuration

The integration snippet uses `mode: 'kdd'` and `numberSource: 'vtnet'`. v3.0 snippets without `numberSource` also use VTNET.

| Item | Difference from VAAA |
|---|---|
| How the `sid` is obtained | The SDK calls `GET /ident`. Without a `sid`, it opens the carrier authentication gateway in a hidden iframe, receives the result via `postMessage`, and polls `GET /ident/result` in parallel. |
| `vtnetTimeoutMs` | Default `120000`. Time limit for gateway authentication, in ms. The authentication session lasts 120 seconds by default; a longer timeout does not extend it. |
| `popup`, `onAuthUrl` | `popup` defaults to `false`: the gateway opens in a hidden iframe with no user action. With `true`, call `getSid()` from a user click. `onAuthUrl` receives the gateway URL when the browser blocks the pop-up. |
| CSP | Add `frame-src` for the carrier gateway and the TelcoAds identification server. |
| Waiting time | Without a `sid`, waiting includes `timeoutMs` for the first request and `vtnetTimeoutMs` for authentication. |
| Not identified | Returns `status: no_match`, with no pause. |

```mermaid
sequenceDiagram
    participant W as Website
    participant S as Web SDK
    participant T as TelcoAds
    participant G as Carrier gateway
    W->>S: getSid()
    alt sid in cache
        S-->>W: sid
    else Identification needed
        S->>T: GET /ident
        alt Immediate result
            T-->>S: ok or no_match
        else Authentication needed
            T-->>S: authorize_url and state_id
            S->>G: Open hidden iframe
            par Authentication
                G-->>T: Redirect back to TelcoAds
                T-->>S: postMessage
            and Fallback polling
                S->>T: GET /ident/result
                T-->>S: pending or result
            end
        end
        S-->>W: sid or null
    end
```

### VTNET troubleshooting

| Symptom | What to do |
|---|---|
| Network shows `GET /ident` instead of `POST /identify` | The snippet is configured for VTNET. If the Publisher registered for VAAA, ask your TelcoAds contact for the correct snippet. |
| HTTP 200 but no `sid` yet | If there is an `authorize_url`, the SDK is still waiting for authentication. Check the iframe, `frame-src` and `/ident/result` in Network. |
| `status` is `no_match` | Subscriber not identified. Send the ad request without `sid`. |
| HTTP 503, `KDD_UNAVAILABLE` | The Publisher does not have VTNET de-identification enabled. Contact TelcoAds. |

### Identification API — GET /ident

The SDK calls this API when it has no usable cached `sid`. The server returns the `sid` immediately when it already holds a valid one for the same Publisher and access network.

#### Endpoint

```
GET {{TELCOADS_BASE_URL}}/ident?site_id={{site-id}}&client_id={{publisher-client-id}}&nonce={{nonce}}&channel_type=website
```

#### Headers

| Name | Required | Example | Description |
|---|---|---|---|
| `Origin` | Yes (set by the browser) | `https://news.example.vn` | Publisher page origin, must be HTTPS. The result is only delivered to this origin. |
| `X-Gravitee-Api-Key` | When issued by Viettel | `{{api-key}}` | API Gateway plan key. Sent by the SDK when `apiKey` is set. |
| `Accept` | Recommended | `application/json` | Expected response type. |

#### Query parameters

| Field | Type | Required | Validation | Description |
|---|---|---|---|---|
| `site_id` | string | Yes | Not empty. No `~` | Publisher website code. |
| `client_id` | string | Yes | Active Publisher with VTNET de-identification | Publisher code issued by TelcoAds. |
| `nonce` | string | Yes | Exactly 24 hex characters | Random session value generated by the SDK to match the result to the session. |
| `channel_type` | string | No | `website` or `app` | Access channel. |

#### Success response — 200 OK

Check the `status` field to tell the two forms apart.

**Form 1 — no `status`.** The SDK must open the authentication gateway.

| Field | Type | Description |
|---|---|---|
| `authorize_url` | string | Gateway URL for the SDK to open in a hidden iframe. Single use, open immediately. |
| `state_id` | string | Identification session ID, used with `GET /ident/result`. |
| `expire_in` | integer | Seconds the session remains valid, default 120. |
| `error_code`, `error_message` | string | Empty strings on success. |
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

**Form 2 — has `status`.** An `ok` result (valid `sid` already exists) or `no_match` is returned directly, with the structure of the [VTNET identification result](#vtnet-identification-result).

#### VTNET identification result

The SDK only accepts messages from the TelcoAds server with the right `source` and session `nonce`. When the gateway finishes, TelcoAds posts a JSON object to the Publisher page via `postMessage`. The same object is returned in form 2 of `/ident` and by `/ident/result`.

| Field | Type | Description |
|---|---|---|
| `source` | string | Always `telcoad-ident`. The SDK uses it to filter messages. |
| `status` | string | `ok`: identified. `no_match`: not identifiable (Wi-Fi, outside the Viettel network). `error`: processing error, see `error_code`. `pending`: only from `/ident/result`. |
| `ident_token` | string | Only when `status = ok`. This is the `sid` used for segment matching. |
| `ttl` | integer | Only when `status = ok`. Seconds the `sid` remains valid, up to the Publisher's configured lifetime (default 300). |
| `nonce` | string | The `nonce` the SDK sent to `/ident`. |
| `error_code`, `error_message` | string | Empty strings when there is no error. |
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

`no_match` is not an error. It is a valid result when the user is outside identification coverage. Continue with non-personalized ads.

#### GET /ident error codes

These HTTP codes apply to `GET /ident` and `GET /ident/result`.

| HTTP | `error_code` | Common cause | Action |
|---|---|---|---|
| 400 | `INVALID_INPUT` | Missing or empty `site_id`, `client_id`. `site_id` contains `~`. `nonce` is not 24 hex characters. Calling page is not HTTPS (missing or wrong Origin). | Fix the integration; do not resend the same data. |
| 401 | `UNAUTHORIZED` | `client_id` does not exist, is inactive or lacks the Publisher role. | Check clientId and environment. Contact TelcoAds if needed. |
| 400 | `STATE_INVALID` | `/ident/result` called from another origin or with a different `nonce`. | Do not resend. |
| 400 | `STATE_EXPIRED` | `/ident/result`: session expired (default 120 seconds) or result already read. | The old session has no result left. Do not call again. |
| 404 | `IDENT_DISABLED` | Identification is not enabled in the environment being called. | Contact TelcoAds. |
| 503 | `KDD_UNAVAILABLE` | The Publisher does not have VTNET de-identification enabled. | Contact TelcoAds. |
| 429 | `RATE_LIMIT_EXCEEDED` | Too many identification requests. | The SDK returns `null`; the next call retries. |
| 500 | `INTERNAL_ERROR` | System error. | The SDK returns `null`. Note the `request_id` and contact Viettel if it persists. |

When the identification result has `status = error`, see these codes.

| `error_code` | Common cause |
|---|---|
| `VTNET_TIMEOUT`, `VTNET_AUTH_FAILED`, `VTNET_BAD_RESPONSE` | Error during subscriber authentication (slow, rejected or invalid response). The SDK handles these codes together; websites need no per-code handling. |
| `DCR_UNAVAILABLE` | Segment data system temporarily unavailable. |
| `STATE_INVALID` | Invalid session (different access network or partner than when the session opened). |
| `INTERNAL_ERROR` | System error. |

If no valid `sid` is received, the SDK returns `null`. Include the `request_id` when asking TelcoAds for support.

### Fallback result — GET /ident/result

The SDK calls this API in parallel with waiting for `postMessage`, in case the message is lost. The result is kept for 60 seconds, can be read once, and is only returned to the same origin with the session's `nonce`. The SDK polls every 1.5 seconds while waiting for authentication.

```
GET {{TELCOADS_BASE_URL}}/ident/result?state_id={{state-id}}&nonce={{nonce}}&channel_type=website
```

| Field | Type | Required | Validation | Description |
|---|---|---|---|---|
| `state_id` | string | Yes | Value received from `/ident` | Identification session ID. |
| `nonce` | string | Yes | Same `nonce` sent to `/ident` | Random session value. |
| `channel_type` | string | No | `website` or `app` | Access channel, same as sent to `/ident`. Sent by the SDK. |

The response is a [VTNET identification result](#vtnet-identification-result), where `status` may also be `pending`: no result yet, ask again later. An expired session or an already-read result returns HTTP 400 `STATE_EXPIRED`; do not call again. HTTP errors are listed in [GET /ident error codes](#get-ident-error-codes).
