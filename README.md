# TelcoAds Web SDK

**Tiếng Việt** · [English](README.en.md)

Web SDK được tích hợp trên website của Publisher để lấy `sid` tại thời điểm người dùng truy cập và chuyển `sid` cùng ad request sang hệ thống Adtech/DSP. SDK là 1 file vanilla JS (~5,8 KB), không dependency, không cần build.

**Phiên bản hiện tại: v3.0.0** — luồng khử định danh qua nguồn VTNET. `sid` là mã khử định danh chứa sẵn tập segment và thời hạn. Mã gọi SDK vẫn là `TelcoAds.init()` rồi `TelcoAds.getSid()`, nhưng cấu hình `init()` lấy nguyên từ mã tích hợp trên TelcoAds Portal.

> Tài liệu tích hợp đầy đủ (Web SDK, API đối ứng segment cho DSP, mã lỗi, retry…) xem tại **[docs/integration-guide.md](docs/integration-guide.md)**.

## Cài đặt SDK

Lấy mã tích hợp trên TelcoAds Portal (**Quản lý đối tác → Cấu hình dịch vụ → Cấp SDK**) và dán nguyên vào trang. Mã này đã có sẵn địa chỉ tải `telcoads-live-sdk.min.js` và giá trị `integrity`. Không tự cấu hình Base URL hay môi trường.

Bản phát hành nằm ở [`dist/telcoads-live-sdk.min.js`](dist/telcoads-live-sdk.min.js) tại tag `v3.0.0`, dùng để đối chiếu hoặc tự host:

```
integrity="sha384-n5l8MUtON6A8u6q585q38a9kLMq3gjEec1qc6AQGaSXqC6GsvhH6uPMe9E+zj/+1"
```

Tự host thì dùng đúng tệp này và giữ nguyên `integrity`.

## Nhúng và khởi tạo

```html
<script src="https://{{cdn-host}}/telcoads-live-sdk.min.js"
        integrity="sha384-{{mã SRI do Portal cấp}}"
        crossorigin="anonymous"></script>
<script>
  TelcoAds.init({
    mode: 'kdd',                         // giữ nguyên theo Portal
    partnerId: '{{data-vendor-id}}',     // giữ nguyên theo Portal
    siteId: '{{site-id}}',               // mã website, không chứa ký tự ~
    clientId: '{{publisher-client-id}}', // mã Publisher do TelcoAds cấp
    endpoint: 'https://{{api-host}}/identify' // giữ nguyên; SDK tự gọi /ident
  });

  // tại thời điểm gửi ad request:
  TelcoAds.getSid().then(function (sid) {
    // sid là chuỗi -> gắn vào ad request gửi Adtech/DSP
    // sid là null  -> gửi ad request KHÔNG kèm sid (quảng cáo không cá nhân hoá)
  });
</script>
```

- `getSid()` không bao giờ throw hay reject. Mọi lỗi đều trả về `null`, để luồng quảng cáo không bị gián đoạn.
- `init()` throw `TypeError` ngay nếu cấu hình sai (thiếu `siteId`, `clientId`, `endpoint`; `endpoint` không phải https hoặc không kết thúc bằng `/ident` hay `/identify`; `siteId` chứa `~`). Nếu cấu hình lấy từ nguồn động, nên bọc `init()` trong `try/catch`.

Ví dụ tại [`examples/basic-website`](examples/basic-website).

## Tham số `init()`

| Tham số | Bắt buộc | Mặc định | Mô tả |
|---|---|---|---|
| `siteId` | Có | — | Mã website. Không chứa ký tự `~`. |
| `clientId` | Có | — | Mã Publisher do TelcoAds cấp. Sai hoặc chưa kích hoạt sẽ nhận `401`. |
| `endpoint` | Có | — | URL máy chủ định danh theo mã Portal, https, kết thúc bằng `/ident` hoặc `/identify`. SDK luôn gọi `/ident`. |
| `mode`, `partnerId` | Theo mã Portal | — | Giữ nguyên như mã tích hợp. |
| `channelType` | Không | `website` | `website` hoặc `app`. |
| `timeoutMs` | Không | `15000` | Thời gian chờ tối đa của request `/ident`. |
| `vtnetTimeoutMs` | Không | `120000` | Thời gian chờ tối đa kết quả xác thực qua cổng nhà mạng. |
| `popup` | Không | `false` | `true` để mở cổng xác thực trong cửa sổ bật lên (phải gọi `getSid()` trong thao tác bấm). |
| `onAuthUrl` | Không | — | Chỉ dùng khi `popup: true`: nhận URL cổng xác thực khi cửa sổ bị chặn. |
| `apiKey` | Không | — | Khoá gói dịch vụ API Gateway do Viettel cấp (nếu có). Giá trị công khai. |

## Hành vi SDK

- `sid` lưu ở localStorage khoá `telcoads:sid`, thời hạn theo `ttl` máy chủ trả. SDK tự trừ hao 5 giây và tự định danh lại khi hết hạn hoặc khi đổi site, Publisher, cấu hình.
- Nhiều ad slot cùng gọi `getSid()` chỉ sinh 1 phiên định danh (single-flight).
- Chưa có `sid` thì SDK mở cổng xác thực trong iframe ẩn, nhận kết quả qua `postMessage` và hỏi song song `/ident/result` mỗi 1,5 giây.
- `no_match` (Wi-Fi, ngoài mạng Viettel), 401, lỗi tạm: trả `null`, không ghi nhớ. Lần gọi sau thử lại.
- Xem nguyên nhân lần gọi gần nhất bằng `TelcoAdsLive.inspect()`.

## Lưu ý khi tích hợp

- Trang phải chạy HTTPS (trừ `http://localhost` khi phát triển).
- Gỡ Web SDK v2.0.1 (`telcoads-sdk-v2.min.js`) trước khi nhúng bản này. Hai bản dùng chung biến toàn cục `TelcoAds`.
- CSP (nếu có): `script-src` tới máy chủ CDN của SDK, `connect-src` tới máy chủ định danh TelcoAds, `frame-src` tới máy chủ cổng xác thực nhà mạng và máy chủ định danh TelcoAds (Viettel cung cấp theo môi trường).
- Không nhúng credential DSP vào trang web. API đối ứng segment luôn gọi từ backend, qua mTLS.
- Thời hạn `sid` do Viettel cấu hình theo từng Publisher (60 đến 86.400 giây, mặc định 300). Coi `sid = null` là bình thường: vẫn gửi ad request, chỉ là không có segment.

## Nâng cấp từ v2.0.1

1. Lấy mã tích hợp mới trên TelcoAds Portal (hoặc nhận từ Viettel).
2. Gỡ thẻ `<script>` của `telcoads-sdk-v2.min.js` và đoạn `init()` cũ, dán nguyên mã tích hợp mới.
3. Kiểm tra CSP như mục Lưu ý ở trên.
4. Báo DSP chuyển từ `POST /v1/match` sang `POST /api/v1/matching/deidentified`.

Chi tiết: [Nâng cấp từ Web SDK v2.0.1](docs/integration-guide.md#nâng-cấp-từ-web-sdk-v201).

## Changelog

Xem [CHANGELOG.md](CHANGELOG.md).

## Hỗ trợ

Liên hệ đầu mối tích hợp TelcoAds được cấp cho đối tác của bạn. Khi báo lỗi, gửi kèm `request_id` trong response của TelcoAds.

## Giấy phép

Xem [LICENSE](LICENSE).
