# TelcoAds Web SDK

[Tiếng Việt](README.md) · **English**

The Web SDK runs on a Publisher's website to obtain a `sid` when a user visits and pass it, with the ad request, to the Adtech/DSP system. The SDK is a single vanilla JS file (~5.8 KB) with no dependencies and no build step.

**Current version: v3.0.0** — de-identified flow via VTNET. The `sid` is a de-identified token containing the user's segment set and expiry. SDK calls are still `TelcoAds.init()` then `TelcoAds.getSid()`, but the `init()` configuration is copied as-is from the integration snippet in the TelcoAds Portal.

> Full integration guide (Web SDK, Segment Matching API for DSPs, error codes, retries…): **[docs/integration-guide.en.md](docs/integration-guide.en.md)**.

## Coverage

Only Viettel mobile subscribers on the Viettel mobile data network in Vietnam can be identified. For everyone else (Wi-Fi, other carriers, outside Vietnam) `getSid()` returns `null`, which is expected.

## Installing the SDK

Get the integration snippet from the TelcoAds Portal (**Partner management → Service configuration → Issue SDK**) and paste it into your page as-is. It already contains the `telcoads-live-sdk.min.js` URL and the `integrity` value. Do not configure the base URL or environment yourself.

The released file is [`dist/telcoads-live-sdk.min.js`](dist/telcoads-live-sdk.min.js) at tag `v3.0.0`, for verification or self-hosting:

```
integrity="sha384-n5l8MUtON6A8u6q585q38a9kLMq3gjEec1qc6AQGaSXqC6GsvhH6uPMe9E+zj/+1"
```

If you self-host, use this exact file and keep the same `integrity`.

## Embedding and initialization

```html
<script src="https://{{cdn-host}}/telcoads-live-sdk.min.js"
        integrity="sha384-{{SRI hash issued by the Portal}}"
        crossorigin="anonymous"></script>
<script>
  TelcoAds.init({
    mode: 'kdd',                         // keep as in the Portal snippet
    partnerId: '{{data-vendor-id}}',     // keep as in the Portal snippet
    siteId: '{{site-id}}',               // website code, must not contain ~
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

- `getSid()` never throws or rejects. Every error resolves to `null` so the ad flow is never interrupted.
- `init()` throws `TypeError` immediately on bad configuration (missing `siteId`, `clientId`, `endpoint`; `endpoint` not https or not ending in `/ident` or `/identify`; `siteId` containing `~`). If configuration comes from a dynamic source, wrap `init()` in `try/catch`.

Example in [`examples/basic-website`](examples/basic-website).

## `init()` options

| Option | Required | Default | Description |
|---|---|---|---|
| `siteId` | Yes | — | Website code. Must not contain `~`. |
| `clientId` | Yes | — | Publisher code issued by TelcoAds. A wrong or inactive value returns `401`. |
| `endpoint` | Yes | — | Identification server URL from the Portal snippet, https, ending in `/ident` or `/identify`. The SDK always calls `/ident`. |
| `mode`, `partnerId` | Per Portal snippet | — | Keep as in the snippet. |
| `channelType` | No | `website` | `website` or `app`. |
| `timeoutMs` | No | `15000` | Maximum wait for the `/ident` request. |
| `vtnetTimeoutMs` | No | `120000` | Maximum wait for the carrier gateway authentication result. |
| `popup` | No | `false` | `true` opens the gateway in a pop-up (call `getSid()` inside a click handler). |
| `onAuthUrl` | No | — | Only with `popup: true`: receives the gateway URL when the pop-up is blocked. |
| `apiKey` | No | — | API Gateway plan key issued by Viettel (if any). Public value. |

## SDK behavior

- The `sid` is stored in localStorage under `telcoads:sid`, with expiry from the server's `ttl`. The SDK subtracts a 5-second margin and re-identifies on expiry or when the site, Publisher or configuration changes.
- Several ad slots calling `getSid()` together share one identification session (single-flight).
- With no `sid`, the SDK opens the gateway in a hidden iframe, receives the result via `postMessage`, and polls `/ident/result` every 1.5 seconds in parallel.
- `no_match` (Wi-Fi, outside the Viettel network), 401, temporary errors: returns `null`, nothing cached. The next call retries.
- Inspect the cause of the last call with `TelcoAdsLive.inspect()`.

## Integration notes

- Pages must be served over HTTPS (except `http://localhost` for development).
- Remove Web SDK v2.0.1 (`telcoads-sdk-v2.min.js`) before embedding this version. Both use the global `TelcoAds`.
- CSP (if used): `script-src` for the SDK's CDN host, `connect-src` for the TelcoAds identification server, `frame-src` for the carrier gateway host and the TelcoAds identification server (provided by Viettel per environment).
- Never embed DSP credentials in a web page. The Segment Matching API is always called from a backend over mTLS.
- The `sid` lifetime is configured by Viettel per Publisher (60 to 86,400 seconds, default 300). Treat `sid = null` as normal: still send the ad request, just without segments.

## Upgrading from v2.0.1

1. Get the new integration snippet from the TelcoAds Portal (or from Viettel).
2. Remove the `<script>` tag for `telcoads-sdk-v2.min.js` and the old `init()` block, then paste the new snippet as-is.
3. Check your CSP as described above.
4. Ask your DSP to move from `POST /v1/match` to `POST /api/v1/matching/deidentified`.

Details: [Upgrading from Web SDK v2.0.1](docs/integration-guide.en.md#upgrading-from-web-sdk-v201).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Support

Contact the TelcoAds integration contact assigned to your organization. When reporting an issue, include the `request_id` from the TelcoAds response.

## License

See [LICENSE](LICENSE).
