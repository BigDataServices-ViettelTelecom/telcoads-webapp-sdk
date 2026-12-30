# TelcoAds Web SDK

[Tiếng Việt](README.md) · **English** · [Full integration guide](docs/integration-guide.en.md)

Web SDK **v4.0.0** gives the website a `sid` to include in ad requests. The SDK calls a single API, `GET /ident`, for all three services: VAAA identification, VAAA de-identification and VTNET de-identification. The TelcoAds server picks the flow from the service configured for the Publisher, so the snippet is the same for all three. The DSP backend matches segments through `POST /v1/match` with a JWS signature.

> **Before you upgrade.** SDK v4.0.0 works only after Viettel has upgraded the identification server in your environment. Until Viettel confirms this, keep the SDK and snippet you are running ([v3.1.0](https://github.com/BigDataServices-ViettelTelecom/telcoads-webapp-sdk/releases/tag/v3.1.0)).

| Task | Guide |
|---|---|
| Embed the SDK for the first time | [Website integration](docs/integration-guide.en.md#website-integration-with-the-web-sdk) |
| Connect a DSP backend | [Certificate, JWS signing and match results](docs/integration-guide.en.md#backend-integration-with-the-telcoads-api) |
| Upgrade from v3.0 or v3.1 | [Replace the SDK and snippet](docs/integration-guide.en.md#upgrading-from-v30-or-v31) |
| Upgrade from v2.0.1 | [Replace the SDK, snippet and DSP authentication](docs/integration-guide.en.md#upgrading-from-web-sdk-v201) |
| No `sid` returned | [Test cases](docs/integration-guide.en.md#post-integration-checklist) · [Troubleshooting](docs/integration-guide.en.md#when-there-is-no-sid) |

## Try the SDK on a website

1. Get the integration snippet from Viettel: the SDK script tag and the `TelcoAds.init(...)` block.
2. Replace the sample block in the [HTML example](examples/basic-website/index.html). Change only `siteId` and keep the other values. The SDK has no dependencies or build step.
3. Open the page over HTTPS on a phone using Viettel 4G/5G with Wi-Fi off. The page calls `TelcoAds.getSid()` and reports the result.

If the SDK returns a string, send it in the field agreed with the DSP. If it returns `null` or misses the [ad deadline](docs/integration-guide.en.md#3-attach-the-sid-to-the-ad-request), send the ad request without `sid`. Keep DSP keys and matching calls on the backend.

## Release file

For self-hosting, use [telcoads-live-sdk.min.js](dist/telcoads-live-sdk.min.js) at tag `v4.0.0` with this integrity attribute.

```html
integrity="sha384-hgOEKMfa+6A+F9Ns4YuXB0sbv/OFc2u4K0P7kTBfpWQCcpXiPaLnjdDWub4rFItw"
```

[SDK options](docs/integration-guide.en.md#init-options) · [CSP](docs/integration-guide.en.md#csp-configuration) · [SDK behavior](docs/integration-guide.en.md#sdk-behavior)

## Support

Include the `request_id` if available when contacting TelcoAds. Omit the `sid` and any secrets.

[Changelog](CHANGELOG.md) · [License](LICENSE)
