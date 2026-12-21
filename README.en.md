# TelcoAds Web SDK

[Tiếng Việt](README.md) · **English** · [Full integration guide](docs/integration-guide.en.md)

Web SDK **v3.1.0** gives the website a `sid` to include in ad requests. Each Publisher registers one service with Viettel. The service determines the type of `sid` and the matching endpoint for the demand-side platform (DSP). The main service is **VAAA de-identification**.

| Registered service | SDK configuration | SDK request | DSP matching endpoint |
|---|---|---|---|
| **VAAA de-identification** (main service) | `mode: 'kdd'`, `numberSource: 'vaaa'` | `POST /identify` | `POST /api/v1/matching/deidentified` |
| VAAA identification | `mode: 'vaaa'` | `POST /identify` | `POST /v1/match` |
| VTNET de-identification (optional) | `mode: 'kdd'`, `numberSource: 'vtnet'` | `GET /ident` | `POST /api/v1/matching/deidentified` |

Existing v3.0 snippets with `mode: 'kdd'` and no `numberSource` still use VTNET. To move to VAAA de-identification, replace the entire snippet with the new one your TelcoAds contact sends. The DSP keeps the `/deidentified` API.

## Try the SDK on a website

1. Send your TelcoAds contact the domains that will embed the SDK (including `www`, subdomains, staging). Viettel sends back the integration snippet: the SDK script tag and the `TelcoAds.init(...)` block.
2. Replace the sample block in the [HTML example](examples/basic-website/index.html). Keep the file URL, `integrity` value and configuration from the snippet. The SDK has no dependencies or build step.
3. Open the page over HTTPS on a phone using Viettel 4G/5G in Vietnam with Wi-Fi off. The page calls `TelcoAds.getSid()` and reports the result.

If the SDK returns a string, send it in the field agreed with the DSP. If it returns `null` or misses the [ad deadline](docs/integration-guide.en.md#3-attach-the-sid-to-the-ad-request), send the ad request without `sid`. Keep DSP credentials and matching calls on the backend.

[SDK options](docs/integration-guide.en.md#init-options) · [CSP](docs/integration-guide.en.md#csp-configuration) · [Upgrade](docs/integration-guide.en.md#upgrading-from-web-sdk-v201) · [Testing](docs/integration-guide.en.md#post-integration-checklist) · [DSP integration](docs/integration-guide.en.md#backend-integration-with-the-telcoads-api)

## Release file

For self-hosting, use [telcoads-live-sdk.min.js](dist/telcoads-live-sdk.min.js) at tag `v3.1.0` with this integrity attribute.

```html
integrity="sha384-MoCucIlysHHRiGvxGnsCNLkEWrH0qg3hSC72Z2A6SOXmNNPPDroSH6FoNnV1mJaO"
```

## Support

Include the `request_id` if available when contacting TelcoAds. Omit the `sid` and any secrets.

[Changelog](CHANGELOG.md) · [License](LICENSE)
