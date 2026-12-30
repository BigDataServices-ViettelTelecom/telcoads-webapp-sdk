# Tích hợp TelcoAds trên website và backend DSP

Web SDK **v4.0.0** · Tài liệu 4.0 · 29/12/2026 · [English](integration-guide.en.md)

Web SDK **v4.0.0** lấy mã `sid` để website gửi cùng yêu cầu quảng cáo. SDK gọi một API định danh duy nhất là `GET /ident` cho cả ba dịch vụ. Máy chủ TelcoAds chọn luồng theo dịch vụ Viettel đã cấu hình cho Publisher, nên mã tích hợp giống nhau ở cả ba dịch vụ.

> **Điều kiện sử dụng.** SDK v4.0.0 chỉ chạy đúng khi máy chủ định danh ở môi trường của bạn đã được Viettel nâng cấp. Viettel sẽ thông báo khi nâng cấp xong. Khi chưa có thông báo, giữ nguyên SDK và mã tích hợp đang chạy. Nếu dùng sớm, hai dịch vụ qua VAAA luôn trả `null`. Tài liệu cho SDK đang chạy nằm trong [release v3.1.0](https://github.com/BigDataServices-ViettelTelecom/telcoads-webapp-sdk/releases/tag/v3.1.0).

| Vai trò | Công việc | Mục hướng dẫn |
|---|---|---|
| Website (Publisher) | Nhúng SDK, lấy `sid` và chuyển cho nền tảng quảng cáo | [Tích hợp website](#tích-hợp-website-với-web-sdk) |
| Máy chủ của nền tảng mua quảng cáo (DSP) | Dùng `sid` để kiểm tra người dùng thuộc segment nào trong danh sách mục tiêu | [Tích hợp backend](#tích-hợp-backend-với-telcoads-api) |
| Hệ thống đang dùng v3.0, v3.1 | Thay SDK và mã tích hợp | [Nâng cấp từ v3.0, v3.1](#nâng-cấp-từ-v30-v31) |
| Hệ thống đang dùng v2.0.1 | Thay SDK, mã tích hợp và cách DSP xác thực | [Nâng cấp từ v2.0.1](#nâng-cấp-từ-web-sdk-v201) |

Tra cứu nhanh · [Kiểm thử](#tự-kiểm-tra-sau-khi-tích-hợp) · [Chẩn đoán lỗi](#tìm-nguyên-nhân-khi-không-có-sid) · [Tham số init()](#tham-số-init) · [CSP](#cấu-hình-csp) · [API định danh](#api-định-danh--get-ident) · [Câu hỏi thường gặp](#câu-hỏi-thường-gặp)

## Tổng quan

1. SDK gọi `GET /ident`.
2. Với dịch vụ qua VAAA, TelcoAds nhận diện thuê bao theo IP mạng di động của yêu cầu và trả `sid` ngay trong phản hồi.
3. Với Khử định danh qua VTNET, TelcoAds trả ngay nếu đã có `sid` còn hạn cho cùng Publisher và cùng mạng truy cập. Nếu chưa có, TelcoAds trả địa chỉ cổng xác thực của nhà mạng. SDK mở cổng trong iframe ẩn và nhận `sid` qua `postMessage` hoặc `GET /ident/result`.
4. Publisher gắn `sid` vào yêu cầu quảng cáo gửi DSP. Backend DSP gọi `POST /v1/match` để đối ứng segment.

```mermaid
sequenceDiagram
    participant W as Website
    participant S as Web SDK
    participant T as TelcoAds
    participant D as Backend DSP
    W->>S: getSid()
    alt Còn mã trong bộ nhớ đệm
        S-->>W: sid
    else Cần định danh
        S->>T: GET /ident
        alt Có kết quả ngay
            T-->>S: ident_token và ttl, hoặc lỗi
        else Cần qua cổng xác thực (chỉ VTNET)
            T-->>S: authorize_url và state_id
            S->>S: Mở iframe ẩn
            T-->>S: Kết quả qua postMessage hoặc /ident/result
        end
        S-->>W: sid hoặc null
    end
    W->>D: Yêu cầu quảng cáo, kèm sid nếu có
    D->>T: POST /v1/match, ký JWS
    T-->>D: matched_smg_ids
```

Các API không trả số thuê bao hay thông tin nhận dạng trực tiếp của người dùng. `sid` không chứa số thuê bao hay IP. Publisher và DSP không suy ngược được thuê bao từ `sid`.

### Ba dịch vụ khác nhau ở đâu

Publisher dùng cùng mã tích hợp và cùng cách gọi ở cả ba dịch vụ. Bảng dưới giúp hiểu những gì thấy trong DevTools.

| Hạng mục | Định danh qua VAAA | Khử định danh qua VAAA | Khử định danh qua VTNET |
|---|---|---|---|
| SDK gọi | `GET /ident` | `GET /ident` | `GET /ident` |
| Phản hồi đầu | Có `sid` ngay | Có `sid` ngay | Có `sid` ngay nếu mã cấp trước đó còn hạn. Chưa có thì trả `authorize_url` |
| Bước tiếp theo | Không | Không | SDK mở iframe ẩn, nhận kết quả qua `postMessage`, đồng thời hỏi `/ident/result` mỗi 1,5 giây |
| Khi không nhận diện được | 404 `IDENTIFY_FAILED` | 404 `IDENTIFY_FAILED` | 200, `status` là `no_match` |
| Thời hạn `sid` | 300 giây | Từ 60 đến 86.400 giây, mặc định 300 | Từ 60 đến 86.400 giây, mặc định 300 |
| CSP cần thêm | Không | Không | [`frame-src`](#cấu-hình-csp) |

Khi Viettel đổi dịch vụ của Publisher, website không phải sửa mã tích hợp. `sid` đã lưu trên trình duyệt được dùng tới khi hết hạn. Lần định danh sau đó theo dịch vụ mới.

## Tích hợp website với Web SDK

### 1. Nhận mã tích hợp

Viettel gửi **mã tích hợp** cho từng Publisher, gồm thẻ tải SDK và lệnh `TelcoAds.init(...)`. Trước khi nhúng, kiểm tra các điểm sau.

- Publisher đang hoạt động và đã được Viettel bật một dịch vụ.
- Trang chạy trên HTTPS. Môi trường phát triển dùng `http://localhost`.
- Trình duyệt từ Chrome 66, Edge 79, Firefox 58 hoặc Safari 12.1 trở lên.
- Trang dùng Content Security Policy (CSP) đã cho phép các máy chủ trong [bảng cấu hình CSP](#cấu-hình-csp).
- Website và DSP đã thống nhất tên trường chứa `sid` trong yêu cầu quảng cáo. TelcoAds không quy định trường này.

### 2. Nhúng SDK và khởi tạo một lần

Dán nguyên mã tích hợp vào trang, chỉ sửa `siteId`. Ví dụ dưới đây minh hoạ cấu trúc, giá trị thật lấy từ mã tích hợp.

```html
<script src="https://{{cdn-host}}/telcoads-live-sdk.min.js"
        integrity="sha384-{{integrity-value}}"
        crossorigin="anonymous"></script>
<script>
  TelcoAds.init({
    siteId: 'news.example.vn',                                // mã website do bạn đặt, không chứa ký tự ~
    clientId: '{{publisher-client-id}}',                      // Viettel cấp, giữ nguyên
    endpoint: 'https://{{api-host}}/telco-ads/vt-ident/ident' // giữ nguyên
  });
</script>
```

- Không sửa `src`, `integrity`, `crossorigin`. Trình duyệt từ chối chạy tệp có nội dung khác `integrity`.
- Không thêm `async` hoặc `defer` vào thẻ tải SDK, vì `init()` chạy ngay sau thẻ đó.
- Mỗi lần tải trang gọi `init()` một lần, trước lần gọi `getSid()` đầu tiên.
- Gỡ SDK TelcoAds bản cũ trước khi nhúng bản này. Các bản dùng chung biến toàn cục `TelcoAds`.
- Khi tự lưu trữ SDK, dùng [đúng tệp phát hành](../dist/telcoads-live-sdk.min.js) và [giá trị integrity](../README.md#tệp-phát-hành) tương ứng. Không minify lại, không đổi ký tự xuống dòng. Nếu tệp nằm ở tên miền khác trang web, máy chủ phải trả header `Access-Control-Allow-Origin`.

Không đưa khoá hay thông tin xác thực của DSP vào mã website.

### 3. Gắn sid vào yêu cầu quảng cáo

`getSid()` trả về một Promise, kết quả là chuỗi `sid` hoặc `null`. Hàm này không bao giờ throw hay reject. `null` là trạng thái bình thường khi người dùng dùng Wi-Fi, mạng khác, VPN hoặc hệ thống tạm lỗi. Luôn gửi yêu cầu quảng cáo, kể cả khi không có `sid`.

`getSid()` có thể chờ tối đa `timeoutMs` (15 giây), riêng Khử định danh qua VTNET thêm tối đa `vtnetTimeoutMs` (120 giây). Vì vậy website cần tự đặt hạn chờ cho yêu cầu quảng cáo.

```js
function laySid(choToiDaMs) {
  if (!window.TelcoAds) return Promise.resolve(null); // tệp SDK không tải được
  return Promise.race([
    TelcoAds.getSid(),
    new Promise(function (xong) { setTimeout(xong, choToiDaMs, null); })
  ]);
}

laySid(800).then(function (sid) {      // 800 ms là ví dụ
  var adRequest = { /* các trường hiện có */ };
  if (sid) adRequest.telcoSid = sid;   // tên trường theo thoả thuận với DSP
  guiAdRequest(adRequest);             // luôn gửi, kể cả khi không có sid
});
```

- Quá hạn chờ, yêu cầu quảng cáo được gửi không kèm `sid`. SDK vẫn chạy tiếp và lưu mã cho lần gọi sau.
- Gọi `TelcoAds.getSid()` một lần khi trang vừa tải xong để có sẵn mã cho yêu cầu quảng cáo đầu tiên. Trang phải có `<body>` trước khi gọi.
- Không tự viết vòng lặp gọi lại `getSid()`. SDK tự nghỉ và tự lấy lại.

### Tự kiểm tra sau khi tích hợp

Có thể dùng [trang HTML mẫu](../examples/basic-website/index.html) để kiểm tra riêng bước lấy mã. Trên website đã tích hợp, mở Console của DevTools, chạy `TelcoAds.getSid().then(console.log)` rồi `TelcoAdsLive.inspect()`.

| Tình huống | Kết quả mong đợi |
|---|---|
| Điện thoại dùng 4G/5G Viettel, tắt Wi-Fi, gọi `getSid()` | Không có cửa sổ nào hiện ra. Trả về một chuỗi. `inspect().source` là `GET /ident` |
| Gọi lại khi `sid` còn hạn | Trả cùng `sid`, không có yêu cầu mạng. `inspect().source` là `cache` |
| Mở bằng Wi-Fi hoặc mạng khác | Trả `null`, quảng cáo vẫn chạy. `inspect().error` là `IDENTIFY_FAILED` hoặc `no_match` |
| Gọi lại ngay sau trường hợp trên | Trả `null` ngay, không có yêu cầu mạng. `inspect().source` là `nghỉ sau không match` |
| `clientId` sai | Trả `null`. `inspect().error` là `UNAUTHORIZED` |

Để thử lại từ đầu, xoá mã đã lưu rồi tải lại trang.

```js
localStorage.removeItem('telcoads:sid');
location.reload();
```

### Tìm nguyên nhân khi không có sid

Khi `getSid()` trả `null`, tra giá trị `TelcoAdsLive.inspect().error`.

| `inspect().error` | Nguyên nhân và cách xử lý |
|---|---|
| `IDENTIFY_FAILED`, `no_match` | Không nhận diện được thuê bao. Kiểm tra đã tắt Wi-Fi, VPN và đang dùng dữ liệu di động Viettel. |
| `UNAUTHORIZED` | Sai `clientId`, Publisher đang tạm dừng hoặc chưa bật dịch vụ. Liên hệ Viettel. |
| `INVALID_INPUT` | Tham số sai hoặc trang không chạy HTTPS. Trang nằm trong iframe `sandbox` không có `allow-same-origin` cũng gặp lỗi này. |
| `Lỗi mạng/CORS: …` | Mất mạng, sai `endpoint` hoặc CSP thiếu `connect-src`. Xem tab Console. |
| `Quá thời gian chờ` | Máy chủ không trả lời trong `timeoutMs`. |
| `VTNET hết thời gian chờ` | Cổng xác thực không trả kết quả. Kiểm tra `frame-src` trước. Console báo "Refused to frame" là thiếu chỉ thị này. |
| Mã khác | Xem [bảng mã lỗi GET /ident](#bảng-mã-lỗi-get-ident). |
| Không có lỗi, `TelcoAds` chưa tồn tại | Tệp SDK chưa chạy do sai `integrity`, CSP thiếu `script-src` hoặc bị trình chặn quảng cáo chặn. |

Khi cần hỗ trợ, gửi `request_id` trong phản hồi `/ident`. Không gửi `sid` hoặc toàn bộ kết quả `inspect()`, vì kết quả này chứa `sid`.

## Tích hợp backend với TelcoAds API

Phần này dành cho DSP. Cả ba dịch vụ dùng chung `POST /v1/match`. Mỗi yêu cầu mang một chữ ký số JWS ký bằng khoá riêng của DSP. TelcoAds kiểm tra chữ ký bằng chứng chỉ đã đăng ký cho DSP. Khoá riêng không rời máy chủ của DSP.

> **Thay đổi so với tài liệu 3.2.** Tài liệu 3.2 hướng dẫn hai dịch vụ Khử định danh dùng `POST /api/v1/matching/deidentified` qua mTLS. Từ tài liệu 4.0, cả ba dịch vụ dùng `POST /v1/match` ký JWS, với tên trường khác. DSP đã tích hợp theo tài liệu 3.2 liên hệ đầu mối TelcoAds để thống nhất thời điểm chuyển.

### 1. Chuẩn bị kết nối

| Thông tin | Cách sử dụng |
|---|---|
| `TELCOADS_MATCH_URL` | URL API đối ứng segment theo môi trường TelcoAds cấp, dạng `https://{{api-host}}/telco-ads/vt-segment/v1/match`. |
| `DSP_CLIENT_ID` | Mã DSP do TelcoAds cấp. Dùng làm `iss` trong JWS và CN của chứng chỉ. Khác với `clientId` trên website. |
| Khoá riêng `dsp-client.key` | RSA 2048, DSP tự sinh. Lưu trong hệ thống quản lý bí mật, không đưa vào mã nguồn hay nhật ký. |
| Chứng chỉ `dsp-client.pem` | TelcoAds ký từ yêu cầu ký chứng chỉ (CSR) của DSP và đăng ký cho mã DSP. |
| Danh mục segment | Viettel cung cấp cho DSP. |

#### Tạo và cấp chứng chỉ DSP

1. DSP tạo khoá riêng và CSR trên máy chủ của mình, với CN là mã DSP được cấp.

   ```bash
   openssl req -newkey rsa:2048 -nodes -subj "/CN={{dsp-client-id}}" \
     -keyout dsp-client.key -out {{dsp-client-id}}.csr
   ```

   Chỉ gửi tệp `{{dsp-client-id}}.csr` cho TelcoAds. Không gửi `dsp-client.key`.

2. TelcoAds ký CSR, đăng ký chứng chỉ cho mã DSP (hạn 365 ngày), rồi gửi lại `dsp-client.pem` kèm `ca.pem`.
3. DSP kiểm tra chứng chỉ khớp khoá và do đúng CA ký. Lệnh `diff` không in gì là khoá và chứng chỉ khớp.

   ```bash
   openssl verify -purpose sslclient -CAfile ca.pem dsp-client.pem
   openssl x509 -in dsp-client.pem -noout -subject -enddate
   diff <(openssl x509 -in dsp-client.pem -noout -pubkey) <(openssl pkey -in dsp-client.key -pubout)
   ```

4. DSP thử kết nối bằng cách gọi API với một `sid` bất kỳ dạng `a.b.c.d.e`. Nhận 400 `SID_INVALID` là chữ ký đã được chấp nhận. Nhận 401 `CALLER_UNAUTHORIZED` là chữ ký hoặc đăng ký chưa đúng.

Khi gia hạn hoặc đổi khoá, DSP gửi CSR mới trước khi chứng chỉ cũ hết hạn. TelcoAds đăng ký song song hai chứng chỉ. DSP chuyển sang khoá mới rồi báo TelcoAds gỡ chứng chỉ cũ. Khi nghi lộ khoá riêng, báo TelcoAds khoá mã DSP ngay.

### 2. Gửi sid và danh sách segment mục tiêu

Backend DSP gọi API khi yêu cầu quảng cáo có `sid` và chiến dịch có segment mục tiêu. Thiếu một trong hai thì bỏ qua bước này. Không gọi từ trình duyệt.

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

| Trường | Kiểu | Bắt buộc | Mô tả |
|---|---|---|---|
| `sid` | string | Có | Giá trị website nhận từ `getSid()`, còn hiệu lực. Giữ nguyên chuỗi. |
| `requested_smg_ids` | array&lt;string&gt; | Có | Các mã segment cần đối ứng. Mảng không rỗng, mỗi mã có trong danh mục segment. |

#### Tạo JWS

JWS dạng compact `base64url(header).base64url(claims).base64url(signature)`, base64url không có dấu `=`.

| Phần | Nội dung |
|---|---|
| header | `{"alg":"RS256"}` |
| claims | `{"iss":"{{dsp-client-id}}","aud":"telcoad-match","iat":<now>,"exp":<now+60>,"bh":"<base64url(SHA-256(body))>"}` |
| signature | RSASSA-PKCS1-v1_5 SHA-256 của chuỗi `base64url(header) + "." + base64url(claims)`, ký bằng `dsp-client.key` |

- `bh` là SHA-256 của đúng các byte body gửi đi. Tạo body một lần, băm, rồi gửi nguyên chuỗi byte đó.
- `exp` cách `iat` tối đa 60 giây. Giờ máy chủ DSP lệch quá 30 giây sẽ bị từ chối. Ký mới cho từng yêu cầu.
- Không đi theo chuyển hướng (3xx) kèm header `Authorization`.
- Không ghi `sid`, JWS hay khoá vào nhật ký hoặc gửi sang bên thứ ba.

### 3. Đọc kết quả và chọn quảng cáo

Khi thành công, TelcoAds trả HTTP 200. Đọc mảng **`matched_smg_ids`**.

```json
{
  "matched_smg_ids": ["SEG-172"],
  "error_code": "SUCCESS",
  "error_message": "",
  "request_id": "5d0f6c1e9a3b4c7d8e2f1a0b9c8d7e6f"
}
```

`matched_smg_ids` rỗng là kết quả hợp lệ: người dùng không thuộc segment nào được hỏi. DSP tiếp tục chọn quảng cáo mà không dùng các segment này.

### Xử lý lỗi và retry

Xử lý theo `error_code`. Nội dung `error_message` có thể thay đổi mà không báo trước.

| HTTP | `error_code` | Nguyên nhân thường gặp | Xử lý |
|---|---|---|---|
| 400 | `INVALID_INPUT` | JSON sai, thiếu `sid` hoặc `requested_smg_ids`, mã segment sai dạng hoặc không tồn tại. | Sửa yêu cầu, không gửi lại cùng dữ liệu. |
| 400 | `SID_INVALID` | `sid` của dịch vụ Khử định danh sai định dạng hoặc đã bị sửa. | Không gửi lại. |
| 401 | `CALLER_UNAUTHORIZED` | Thiếu hoặc sai JWS, sai `iss`, `aud`, `bh`, lệch giờ, chứng chỉ chưa đăng ký hoặc hết hạn, mã DSP bị khoá. | Kiểm tra khoá, chứng chỉ, giờ máy. Không gửi lại. |
| 401 | `UNAUTHORIZED` | `sid` của Định danh qua VAAA sai hoặc đã bị sửa. | Không gửi lại. |
| 403 | `CALLER_UNAUTHORIZED` | Mã đã đăng ký nhưng không có vai trò DSP. | Liên hệ TelcoAds. |
| 404 hoặc 401 | `SID_NOT_FOUND` | `sid` đã hết hạn: 404 với dịch vụ Khử định danh, 401 với Định danh qua VAAA. | Coi là không đối ứng được. |
| 404 | `HASHID_NOT_FOUND` | Định danh qua VAAA: không còn dữ liệu của `sid`. | Coi là không đối ứng được. |
| 429 | `RATE_LIMITED` | Vượt giới hạn số lượt gọi của DSP. | Thử lại có giới hạn, tăng dần thời gian chờ. |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống hoặc hệ thống dữ liệu segment tạm gián đoạn. | Thử lại có giới hạn. Không được thì dùng luồng không cá nhân hoá. |

Chỉ thử lại với `RATE_LIMITED` và `INTERNAL_ERROR`, tối đa 2 đến 3 lần, chờ ngẫu nhiên quanh 100, 300 và 900 ms. Dừng ngay khi còn ít thời gian xử lý quảng cáo.

## Nâng cấp từ v3.0, v3.1

| Hạng mục | v3.0, v3.1 | v4.0 |
|---|---|---|
| Tệp SDK | `telcoads-live-sdk.min.js` | Cùng tên tệp, nội dung mới, `integrity` mới |
| `mode`, `numberSource`, `partnerId` | Chọn luồng định danh | Bỏ. Còn khai thì SDK bỏ qua |
| `endpoint` | Kết thúc bằng `/identify` hoặc `/ident` | Kết thúc bằng `/ident`. SDK tự đổi `/identify` |
| API SDK gọi | `POST /identify` hoặc `GET /ident` theo mã tích hợp | Chỉ `GET /ident` |
| Phản hồi qua VAAA | `sid`, kèm `ttl` hoặc `expire_time` | `ident_token`, kèm `ttl` |
| `negativeTtlS` | Chỉ hai dịch vụ qua VAAA (từ v3.1) | Cả ba dịch vụ |
| `inspect().source` | `POST /identify (VAAA)`, `GET /ident (VTNET)` | `GET /ident` |
| Khi đổi dịch vụ | Phải lấy mã tích hợp mới | Không phải sửa gì |
| `getSid()`, cách gắn `sid`, CSP | Như tài liệu 3.2 | Không đổi |

1. Chờ Viettel thông báo môi trường của bạn đã hỗ trợ SDK v4.0. Dùng sớm hơn thì hai dịch vụ qua VAAA luôn trả `null`.
2. Nhận mã tích hợp mới từ Viettel.
3. Thay toàn bộ thẻ tải SDK và đoạn `init()` cũ bằng mã mới. Giữ nguyên `siteId` đang dùng.
4. [Kiểm tra lại trên website](#tự-kiểm-tra-sau-khi-tích-hợp).

Nếu chưa muốn sửa đoạn `init()`, chỉ cần thay `src` và `integrity`. Không thay tệp mà giữ `integrity` cũ, trình duyệt sẽ chặn SDK. Lần đầu sau khi nâng cấp, SDK bỏ `sid` bản cũ đã lưu và định danh lại một lần.

Trang chưa nâng cấp vẫn chạy với SDK cũ, miễn là dịch vụ của Publisher không đổi.

## Nâng cấp từ Web SDK v2.0.1

| Hạng mục | v2.0.1 | v4.0 |
|---|---|---|
| Tệp SDK | `telcoads-sdk-v2.min.js` | `telcoads-live-sdk.min.js`, địa chỉ và `integrity` trong mã tích hợp |
| Tham số bắt buộc | `siteId`, `clientId`. `identUrl` tuỳ chọn | `siteId`, `clientId`, `endpoint` |
| `authTimeoutMs` | Mặc định 8000 | Đổi tên thành `vtnetTimeoutMs`, mặc định 120000 |
| `debug` | Có | Bỏ. Dùng `TelcoAdsLive.inspect()` |
| Thời hạn trong kết quả | `expire_time` (giây Unix) | `ttl` (số giây còn lại) |
| Thời hạn `sid` | Cố định 300 giây | [Theo dịch vụ](#ba-dịch-vụ-khác-nhau-ở-đâu) |
| Đối ứng segment (DSP) | `POST /v1/match`, Basic Auth | `POST /v1/match`, [chữ ký JWS](#tạo-jws) |
| Danh mục segment (DSP) | `GET /v1/segments` | Viettel cung cấp cho DSP |

1. Gỡ thẻ tải `telcoads-sdk-v2.min.js` và đoạn `init()` cũ.
2. Làm theo [Tích hợp website](#tích-hợp-website-với-web-sdk) và kiểm tra [CSP](#cấu-hình-csp).
3. Báo DSP làm [thủ tục cấp chứng chỉ](#tạo-và-cấp-chứng-chỉ-dsp) và ký yêu cầu bằng JWS.

## Tra cứu cấu hình SDK

### Tham số `init()`

Chỉ ba tham số đầu là bắt buộc. Các tham số khác để mặc định, trừ khi Viettel yêu cầu.

| Tham số | Bắt buộc | Mặc định | Mô tả |
|---|---|---|---|
| `siteId` | Có | — | Mã website do bạn đặt. Không chứa ký tự `~`. |
| `clientId` | Có | — | Mã Publisher do Viettel cấp. Giữ nguyên. |
| `endpoint` | Có | — | URL API định danh, https, kết thúc bằng `/ident`. Giữ nguyên. `http://localhost` chỉ dùng khi phát triển. |
| `channelType` | Không | `website` | `website` hoặc `app` (trang mở trong WebView của ứng dụng). |
| `timeoutMs` | Không | `15000` | Thời gian chờ tối đa của yêu cầu `/ident`, tính bằng ms. |
| `negativeTtlS` | Không | `60` | Số giây SDK nghỉ sau khi không định danh được (404, 401 hoặc `no_match`). Áp dụng cho cả ba dịch vụ. |
| `vtnetTimeoutMs` | Không | `120000` | Chỉ với Khử định danh qua VTNET. Thời gian chờ tối đa kết quả từ cổng xác thực, tính bằng ms. |
| `popup` | Không | `false` | Chỉ với Khử định danh qua VTNET. `false` mở cổng xác thực trong iframe ẩn. `true` mở cửa sổ bật lên, khi đó phải gọi `getSid()` trong thao tác bấm. |
| `onAuthUrl` | Không | — | Chỉ dùng khi `popup: true`. Hàm nhận URL cổng xác thực khi cửa sổ bật lên bị chặn. |
| `apiKey` | Không | — | Khoá gói dịch vụ API Gateway, chỉ khai khi Viettel cấp. Giá trị công khai, không phải mật khẩu. |

`init()` throw `TypeError` khi thiếu tham số bắt buộc, `endpoint` không phải https hoặc không kết thúc bằng `/ident` (hay `/identify`), `siteId` chứa `~`, hoặc `channelType` khác `website`, `app`. Nếu cấu hình lấy từ nguồn động, bọc `init()` trong `try/catch`.

### Cấu hình CSP

Chỉ cần làm khi website có dùng CSP.

| Chỉ thị | Giá trị | Dùng để |
|---|---|---|
| `script-src` | Máy chủ chứa tệp SDK, hoặc `'self'` khi tự lưu trữ | Tải tệp SDK. Đoạn `init()` là mã nội tuyến, cần khai nonce hoặc hash, hoặc chuyển sang tệp `.js` riêng |
| `connect-src` | Máy chủ định danh TelcoAds (tên miền trong `endpoint`) | Gọi `/ident`, `/ident/result` |
| `frame-src` | Cổng xác thực nhà mạng (Viettel cung cấp theo môi trường) và máy chủ định danh TelcoAds | iframe ẩn, chỉ cần với Khử định danh qua VTNET |

```
Content-Security-Policy:
  script-src 'self' https://{{cdn-host}} 'nonce-{{page-nonce}}';
  connect-src 'self' https://{{api-host}};
  frame-src https://{{auth-host}} https://{{api-host}};
```

Nên khai sẵn `frame-src` ngay từ đầu để không phải sửa khi dịch vụ được đổi sang Khử định danh qua VTNET. Thiếu `frame-src`, iframe bị chặn và `getSid()` chỉ trả `null` sau khi hết `vtnetTimeoutMs`.

### Hành vi SDK

- **Lưu mã.** SDK lưu `sid` trong `localStorage` với khoá `telcoads:sid` và dùng lại giữa các trang cùng tên miền. SDK ngừng dùng mã trước hạn 5 giây rồi định danh lại. Đổi `siteId`, `clientId`, `endpoint`, `channelType` hoặc `apiKey` thì bỏ mã cũ. Khi trình duyệt chặn `localStorage`, SDK chỉ nhớ trong trang.
- **Gọi đồng thời.** Nhiều vị trí quảng cáo cùng gọi `getSid()` chỉ sinh một lượt định danh.
- **Nghỉ sau khi không định danh được.** Sau 404, 401 hoặc `no_match`, SDK nghỉ `negativeTtlS` giây và trả `null` ngay. Tải lại trang thì SDK thử lại. Lỗi 429, 5xx, mất mạng hoặc hết thời gian chờ không có khoảng nghỉ.
- **HTTPS.** Với Khử định danh qua VTNET, máy chủ từ chối (400) trang `http://`, trừ `http://localhost`.
- **Bảo mật.** Chỉ gửi `sid` cho Adtech, DSP đã có hợp đồng. Không ghi `sid` vào nhật ký công khai.

## API định danh — GET /ident

SDK tự thực hiện toàn bộ phần này. Nội dung dưới đây giúp đối tác kiểm tra khi tích hợp và đối soát khi có sự cố. Máy chủ chọn luồng theo cấu hình của `client_id`. IP lấy từ kết nối, không nhận IP do trang gửi.

```
GET {{TELCOADS_BASE_URL}}/ident?site_id={{site-id}}&client_id={{publisher-client-id}}&nonce={{nonce}}&channel_type=website
```

| Header | Bắt buộc | Mô tả |
|---|---|---|
| `Origin` | Có, trình duyệt tự gắn | Trang gốc của Publisher. Khử định danh qua VTNET yêu cầu HTTPS và chỉ trả kết quả cho đúng trang gốc này. |
| `X-Gravitee-Api-Key` | Khi Viettel cấp | Khoá gói dịch vụ API Gateway. SDK gửi khi có tham số `apiKey`. |

| Tham số query | Bắt buộc | Điều kiện | Mô tả |
|---|---|---|---|
| `site_id` | Có | Không rỗng, không chứa ký tự `~` | Mã website Publisher. |
| `client_id` | Có | Publisher đang hoạt động, đã bật một dịch vụ | Mã Publisher được TelcoAds cấp. |
| `nonce` | Có | Đúng 24 ký tự hex | Mã ngẫu nhiên SDK sinh cho mỗi lượt để khớp kết quả với đúng phiên. Dịch vụ qua VAAA chỉ trả lại giá trị này, không kiểm tra. |
| `channel_type` | Không | `website` hoặc `app` | Kênh truy cập. Bỏ trống là `website`. |

### Phản hồi thành công — 200 OK

Mọi phản hồi có header `Cache-Control: no-store`.

**Dạng 1 — Có `status`.** Kết quả có ngay. Hai dịch vụ qua VAAA luôn trả dạng này. Khử định danh qua VTNET trả dạng này khi `sid` cấp trước đó còn hạn hoặc đã biết không định danh được.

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

| Trường | Kiểu | Mô tả |
|---|---|---|
| `source` | string | Luôn là `telcoad-ident`. |
| `status` | string | `ok`: định danh thành công. `no_match`: không định danh được, chỉ có ở Khử định danh qua VTNET. `error`: lỗi xử lý, xem `error_code`. `pending`: chỉ có ở `/ident/result`. |
| `ident_token` | string | Chỉ có khi `status = ok`. Đây chính là `sid`. |
| `ttl` | integer | Chỉ có khi `status = ok`. Số giây `sid` còn hiệu lực tại thời điểm trả. |
| `nonce` | string | Giá trị `nonce` SDK đã gửi. |
| `error_code`, `error_message` | string | Chuỗi rỗng khi không có lỗi. |
| `request_id` | string | Mã truy vết, gửi kèm khi cần TelcoAds hỗ trợ tra soát. |

**Dạng 2 — Không có `status`.** Cần qua cổng xác thực, chỉ có ở Khử định danh qua VTNET.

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

| Trường | Kiểu | Mô tả |
|---|---|---|
| `authorize_url` | string | Địa chỉ cổng xác thực để SDK mở trong iframe ẩn. Chỉ dùng một lần và phải mở ngay. |
| `state_id` | string | Mã phiên định danh, dùng cho `GET /ident/result`. |
| `expire_in` | integer | Số giây phiên định danh còn hiệu lực (120). |

Sau khi cổng xác thực xử lý xong, TelcoAds gửi một đối tượng cùng cấu trúc dạng 1 về trang Publisher bằng `postMessage`. SDK chỉ nhận thông điệp từ đúng máy chủ TelcoAds và đúng `nonce`.

### Bảng mã lỗi GET /ident

Trong mọi trường hợp dưới đây `getSid()` trả `null`. Website gửi yêu cầu quảng cáo không kèm `sid`.

| HTTP | `error_code` | Nguyên nhân thường gặp | Xử lý |
|---|---|---|---|
| 400 | `INVALID_INPUT` | `site_id` thiếu hoặc chứa `~`, `channel_type` sai. Riêng VTNET: `nonce` sai dạng, trang không phải HTTPS. | Sửa tích hợp, không gửi lại cùng dữ liệu. |
| 401 | `UNAUTHORIZED` | `client_id` thiếu, không tồn tại, đang tạm dừng, không phải Publisher hoặc chưa bật dịch vụ. | Kiểm tra `clientId`, liên hệ Viettel. SDK nghỉ `negativeTtlS` giây. |
| 404 | `IDENTIFY_FAILED` | Dịch vụ qua VAAA: không nhận diện được thuê bao (Wi-Fi, ngoài mạng Viettel). | Không phải lỗi. SDK nghỉ `negativeTtlS` giây. |
| 404 | `VTNET_DISABLED` | Luồng qua VTNET chưa được bật ở môi trường đang gọi. | Liên hệ Viettel. |
| 429 | `RATE_LIMIT_EXCEEDED` | Vượt giới hạn số lượt xác thực qua VTNET. | Lần gọi sau SDK thử lại. |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống. | Lần gọi sau SDK thử lại. Kéo dài thì gửi `request_id` cho Viettel. |
| 503 | `SIGNAL_TIMEOUT`, `OVER_TPS` | Dịch vụ qua VAAA: nguồn nhận diện phản hồi chậm hoặc quá tải. | Lần gọi sau SDK thử lại. |
| 503 | `DCR_UNAVAILABLE` | Khử định danh qua VAAA: hệ thống dữ liệu segment tạm gián đoạn. | Lần gọi sau SDK thử lại. |
| 503 | `KDD_UNAVAILABLE` | Dịch vụ Khử định danh của Publisher chưa sẵn sàng hoặc đã bị thu hồi. | Liên hệ Viettel. |

Riêng Khử định danh qua VTNET, lỗi phát sinh sau bước cổng xác thực nằm trong kết quả gửi về trang (`status = error`).

| `error_code` | Nguyên nhân thường gặp |
|---|---|
| `VTNET_TIMEOUT`, `VTNET_AUTH_FAILED`, `VTNET_BAD_RESPONSE` | Cổng xác thực phản hồi chậm, từ chối hoặc trả dữ liệu không hợp lệ. |
| `DCR_UNAVAILABLE` | Hệ thống dữ liệu segment tạm gián đoạn. |
| `STATE_INVALID` | Mạng truy cập hoặc cấu hình đối tác đã đổi so với lúc mở phiên. |
| `KDD_UNAVAILABLE`, `INVALID_INPUT`, `INTERNAL_ERROR` | Dịch vụ chưa sẵn sàng, phản hồi xác thực thiếu dữ liệu hoặc lỗi hệ thống. |

### Lấy kết quả dự phòng — GET /ident/result

Chỉ dùng cho Khử định danh qua VTNET, khi trang không nhận được `postMessage`. Kết quả được giữ 60 giây, chỉ đọc được một lần và chỉ trả cho đúng trang gốc (Origin) cùng `nonce` đã mở phiên. SDK tự thực hiện bước này.

```
GET {{TELCOADS_BASE_URL}}/ident/result?state_id={{state-id}}&nonce={{nonce}}
```

Phản hồi có cấu trúc như dạng 1 ở trên. `status` có thêm giá trị `pending`: chưa có kết quả, hỏi lại sau. Khi `status = error`, mã HTTP là mã lỗi tương ứng và thân vẫn là đối tượng kết quả.

| HTTP | `error_code` | Nguyên nhân |
|---|---|---|
| 400 | `INVALID_INPUT` | `state_id` hoặc `nonce` sai dạng, thiếu Origin hợp lệ. |
| 400 | `STATE_INVALID` | Gọi từ trang gốc khác hoặc `nonce` khác phiên đã mở. |
| 400 | `STATE_EXPIRED` | Phiên quá hạn hoặc kết quả đã được đọc. |

## API định danh — POST /identify

SDK v4.0 không gọi API này. TelcoAds giữ lại để trang còn dùng SDK v3.1 với hai dịch vụ qua VAAA tiếp tục chạy. Tích hợp mới dùng `GET /ident`.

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

Phản hồi 200 giữ dạng cũ: `sid`, kèm `ttl` (Khử định danh qua VAAA) hoặc `expire_time` tính bằng giây Unix (Định danh qua VAAA). `puid` và `eid` luôn là `null`. Mã lỗi như các dòng của dịch vụ qua VAAA trong [bảng mã lỗi GET /ident](#bảng-mã-lỗi-get-ident). Publisher đang ở dịch vụ Khử định danh qua VTNET gọi API này sẽ bị từ chối.

## Câu hỏi thường gặp

**Tôi có cần biết Publisher của mình dùng dịch vụ nào không?** Không. Điểm duy nhất cần để ý là `frame-src` nếu trang có [CSP](#cấu-hình-csp).

**Vì sao tôi luôn nhận `null` khi thử trên máy tính?** Máy tính thường dùng Wi-Fi hoặc mạng dây. Hãy thử trên điện thoại dùng 4G/5G Viettel.

**Vừa chuyển từ Wi-Fi sang 4G nhưng vẫn `null`?** SDK đang trong khoảng nghỉ 60 giây. Tải lại trang rồi thử lại.

**Người dùng có thấy gì trên màn hình không?** Không. Cổng xác thực (nếu có) chạy trong iframe ẩn, trừ khi khai `popup: true`.

**Có phải gọi máy chủ mỗi lần hiển thị quảng cáo không?** Không. `sid` còn hạn được dùng lại, kể cả khi người dùng chuyển trang trong cùng tên miền. Các tên miền con lưu riêng.

**SDK có làm chậm trang không?** Không, nếu trang không chờ `getSid()` để hiển thị và có đặt hạn chờ cho yêu cầu quảng cáo.

**Có dùng được trong WebView của ứng dụng không?** Được khi trang mở từ địa chỉ HTTPS, bật JavaScript và DOM storage. Khai `channelType: 'app'`. Trang mở từ tệp trong ứng dụng (`file://`) không dùng được với Khử định danh qua VTNET.

**Tôi có thể tự gọi `GET /ident` mà không dùng SDK không?** Không khuyến nghị. SDK đã xử lý iframe ẩn, kiểm tra nguồn thông điệp, lưu `sid` và giới hạn số lần gọi.
