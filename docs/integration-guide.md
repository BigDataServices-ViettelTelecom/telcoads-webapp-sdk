# Tích hợp TelcoAds trên website và máy chủ DSP

Web SDK **v4.0.0** · Tài liệu 4.0 · 29/12/2026 · [English](integration-guide.en.md)

Website dùng Web SDK **v4.0.0** để lấy mã `sid` và gửi kèm trong yêu cầu quảng cáo. Cả ba dịch vụ đều dùng chung API định danh `GET /ident`. Máy chủ TelcoAds xử lý yêu cầu theo dịch vụ Viettel đã cấu hình cho từng Publisher. Vì vậy, website dùng chung một đoạn mã nhúng cho cả ba dịch vụ.

| Vai trò | Công việc | Mục hướng dẫn |
|---|---|---|
| Website của Publisher | Nhúng SDK và gửi `sid` cho DSP | [Tích hợp website](#tích-hợp-website-với-web-sdk) |
| Máy chủ của nền tảng mua quảng cáo (DSP) | Dùng `sid` để đối chiếu các nhóm đối tượng (segment) của người dùng với danh sách mục tiêu | [Kết nối với TelcoAds](#tích-hợp-backend-với-telcoads-api) |
| Hệ thống dùng v3.0 hoặc v3.1 | Thay mã nhúng và cập nhật cách DSP gọi API đối chiếu nhóm đối tượng | [Nâng cấp từ v3.0 hoặc v3.1](#nâng-cấp-từ-v30-v31) |
| v2.0.1 | Thay SDK và chuyển từ Basic Auth sang JWS | [Nâng cấp từ v2.0.1](#nâng-cấp-từ-web-sdk-v201) |

Tra cứu nhanh · [Kiểm thử](#tự-kiểm-tra-sau-khi-tích-hợp) · [Chẩn đoán lỗi](#tìm-nguyên-nhân-khi-không-có-sid) · [Tham số init()](#tham-số-init) · [CSP](#cấu-hình-csp) · [API định danh](#api-định-danh--get-ident) · [Tình huống thường gặp](#tình-huống-thường-gặp)

## Tổng quan

1. SDK gọi `GET /ident`.
2. Với hai dịch vụ qua VAAA, TelcoAds nhận diện thuê bao dựa trên địa chỉ IP của kết nối di động và trả `sid` ngay trong phản hồi.
3. Với dịch vụ Khử định danh qua VTNET, TelcoAds trả ngay `sid` nếu mã đã cấp cho cùng Publisher trên cùng mạng truy cập vẫn còn hiệu lực. Nếu chưa có mã hợp lệ, TelcoAds gửi địa chỉ cổng xác thực của nhà mạng. SDK mở cổng này trong iframe ẩn và nhận `sid` qua `postMessage` hoặc `GET /ident/result`.
4. Publisher gửi `sid` cùng yêu cầu quảng cáo cho DSP. Máy chủ DSP gọi `POST /v1/match` để đối chiếu các nhóm đối tượng.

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

Các API không trả về số điện thoại hay thông tin trực tiếp nhận dạng người dùng. Mã `sid` không chứa số điện thoại hoặc địa chỉ IP. Publisher và DSP không thể xác định danh tính thuê bao từ `sid`.

### So sánh ba dịch vụ

Cả ba dịch vụ dùng chung mã nhúng và cách gọi SDK. Bảng sau giúp bạn đọc kết quả trong DevTools.

| Hạng mục | Định danh qua VAAA | Khử định danh qua VAAA | Khử định danh qua VTNET |
|---|---|---|---|
| API do SDK gọi | `GET /ident` | `GET /ident` | `GET /ident` |
| Phản hồi đầu tiên | Trả ngay `sid` | Trả ngay `sid` | Trả ngay `sid` nếu mã đã cấp còn hạn. Nếu chưa có mã hợp lệ, trả `authorize_url`. |
| Bước tiếp theo | Không cần | Không cần | SDK mở iframe ẩn để nhận kết quả qua `postMessage`, đồng thời gọi `/ident/result` mỗi 1,5 giây. |
| Không nhận diện được thuê bao | HTTP 404, `IDENTIFY_FAILED` | HTTP 404, `IDENTIFY_FAILED` | HTTP 200, `status` là `no_match` |
| Thời hạn `sid` | 300 giây | Từ 60 đến 86.400 giây, mặc định 300 | Từ 60 đến 86.400 giây, mặc định 300 |
| Cấu hình CSP bổ sung | Không cần | Không cần | [`frame-src`](#cấu-hình-csp) |

Khi Viettel chuyển dịch vụ cho Publisher, website giữ nguyên mã nhúng. Trình duyệt dùng `sid` đã lưu đến khi hết hạn. Dịch vụ mới áp dụng từ lần định danh tiếp theo.

## Tích hợp website với Web SDK

### 1. Nhận mã nhúng

Viettel cấp cho mỗi Publisher một đoạn **mã nhúng** gồm thẻ tải SDK và lệnh `TelcoAds.init(...)`. Trước khi tích hợp, hãy kiểm tra các điều kiện sau.

- Tài khoản Publisher đang hoạt động và đã được Viettel kích hoạt dịch vụ.
- Trang chạy trên HTTPS. Môi trường phát triển dùng `http://localhost`.
- Trình duyệt từ Chrome 66, Edge 79, Firefox 58 hoặc Safari 12.1 trở lên.
- Trang dùng Content Security Policy (CSP) đã cho phép các máy chủ trong [bảng cấu hình CSP](#cấu-hình-csp).
- Publisher và DSP đã thống nhất trường dùng để gửi `sid` trong yêu cầu quảng cáo. TelcoAds không quy định tên trường này.

### 2. Nhúng SDK và khởi tạo một lần

Dán mã nhúng do Viettel cấp vào trang và chỉ sửa `siteId`. Ví dụ dưới đây minh họa cấu trúc mã nhúng.

```html
<script src="https://{{cdn-host}}/telcoads-live-sdk.min.js"
        integrity="sha384-{{integrity-value}}"
        crossorigin="anonymous"></script>
<script>
  TelcoAds.init({
    siteId: 'news.example.vn',                                // mã website, không chứa ~
    clientId: '{{publisher-client-id}}',                      // Viettel cấp, giữ nguyên
    endpoint: 'https://{{api-host}}/telco-ads/vt-ident/ident' // giữ nguyên
  });
</script>
```

- Không sửa `src`, `integrity`, `crossorigin`. Trình duyệt từ chối chạy tệp có nội dung khác `integrity`.
- Lệnh `init()` chạy ngay sau thẻ tải SDK. Không thêm `async` hoặc `defer` vào thẻ này.
- Mỗi lần tải trang gọi `init()` một lần, trước lần gọi `getSid()` đầu tiên.
- Gỡ SDK cũ trước khi thêm bản mới vì các phiên bản đều dùng biến toàn cục `TelcoAds`.
- Nếu tự lưu trữ SDK, hãy dùng [đúng tệp phát hành](../dist/telcoads-live-sdk.min.js) và [giá trị integrity tương ứng](../README.md#tệp-phát-hành). Không rút gọn lại mã hoặc đổi ký tự xuống dòng. Nếu tệp và trang web khác tên miền, máy chủ lưu tệp phải trả header `Access-Control-Allow-Origin`.

Không đưa khóa hoặc thông tin xác thực của DSP vào mã nguồn website.

### 3. Gắn sid vào yêu cầu quảng cáo

`getSid()` trả về một Promise với kết quả là chuỗi `sid` hoặc `null`. Hàm không phát sinh ngoại lệ và Promise không bị từ chối. SDK có thể trả `null` khi người dùng truy cập qua Wi-Fi, mạng khác, VPN hoặc khi hệ thống gặp lỗi tạm thời. Luôn gửi yêu cầu quảng cáo, kể cả khi không có `sid`.

`getSid()` chờ tối đa `timeoutMs` (15 giây). Với dịch vụ Khử định danh qua VTNET, SDK có thể chờ thêm `vtnetTimeoutMs` (tối đa 120 giây). Website cần đặt giới hạn chờ riêng cho yêu cầu quảng cáo.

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

- Khi hết thời gian chờ, website gửi yêu cầu quảng cáo mà không kèm `sid`. SDK tiếp tục xử lý và lưu mã cho lần gọi sau.
- Gọi `TelcoAds.getSid()` một lần khi trang vừa tải xong để có sẵn mã cho yêu cầu quảng cáo đầu tiên. Trang phải có `<body>` trước khi gọi.
- Không gọi `getSid()` trong vòng lặp. SDK tự quản lý thời gian chờ giữa các lần lấy mã.

### Tự kiểm tra sau khi tích hợp

Dùng [trang HTML mẫu](../examples/basic-website/index.html) để kiểm tra riêng bước lấy mã. Trên website đã tích hợp, mở **Console** trong DevTools, chạy `TelcoAds.getSid().then(console.log)` rồi chạy `TelcoAdsLive.inspect()`.

| Tình huống | Kết quả mong đợi |
|---|---|
| Tắt Wi-Fi, bật 4G/5G Viettel trên điện thoại và gọi `getSid()` | SDK trả về một chuỗi và không mở cửa sổ mới. `inspect().source` có giá trị `GET /ident`. |
| Gọi lại khi `sid` còn hạn | SDK trả cùng `sid` mà không gọi máy chủ. `inspect().source` là `cache`. |
| Truy cập qua Wi-Fi hoặc mạng khác | SDK trả `null`. Quảng cáo vẫn hiển thị. `inspect().error` có giá trị `IDENTIFY_FAILED` hoặc `no_match`. |
| Gọi lại ngay sau lần thử trên | SDK trả `null` ngay mà không gọi máy chủ. `inspect().source` hiển thị `nghỉ sau không match`. |
| Dùng sai `clientId` | SDK trả `null`. `inspect().error` có giá trị `UNAUTHORIZED`. |

Để kiểm tra lại từ đầu, hãy xóa mã đã lưu rồi tải lại trang.

```js
localStorage.removeItem('telcoads:sid');
location.reload();
```

### Tìm nguyên nhân khi không có sid

Khi `getSid()` trả `null`, tra giá trị `TelcoAdsLive.inspect().error`.

| `inspect().error` | Nguyên nhân và cách xử lý |
|---|---|
| `IDENTIFY_FAILED`, `no_match` | Không nhận diện được thuê bao. Kiểm tra kết nối dữ liệu di động Viettel và đảm bảo đã tắt Wi-Fi, VPN. |
| `UNAUTHORIZED` | Mã `clientId` không đúng, tài khoản Publisher bị tạm dừng hoặc dịch vụ chưa được kích hoạt. Liên hệ Viettel. |
| `INVALID_INPUT` | Tham số sai, trang không dùng HTTPS hoặc iframe có thuộc tính `sandbox` nhưng thiếu quyền `allow-same-origin`. |
| `Lỗi mạng/CORS: …` | Kiểm tra kết nối mạng, `endpoint` và chỉ thị `connect-src` trong CSP. Xem chi tiết trong Console. |
| `Quá thời gian chờ` | Máy chủ không trả lời trong `timeoutMs`. |
| `VTNET hết thời gian chờ` | Cổng xác thực chưa trả kết quả. Kiểm tra `frame-src` trước. Nếu Console báo “Refused to frame”, CSP đang thiếu chỉ thị này. |
| Mã khác | Xem [bảng mã lỗi GET /ident](#bảng-mã-lỗi-get-ident). |
| Không có lỗi nhưng `TelcoAds` chưa tồn tại | SDK chưa chạy do sai `integrity`, CSP thiếu `script-src` hoặc trình chặn quảng cáo đã chặn tệp. |

Khi liên hệ với TelcoAds, hãy gửi `request_id` trong phản hồi của `/ident`. Không gửi `sid` hoặc toàn bộ kết quả của `inspect()` vì kết quả này chứa `sid`.

## Tích hợp backend với TelcoAds API

Với cả ba dịch vụ, máy chủ DSP đều gọi `POST /v1/match`. DSP dùng khóa riêng để tạo chữ ký JWS cho từng yêu cầu. TelcoAds kiểm tra chữ ký bằng chứng chỉ đã đăng ký cho DSP. Khóa riêng luôn được giữ trên máy chủ DSP.

### 1. Chuẩn bị kết nối

| Thông tin | Cách sử dụng |
|---|---|
| `TELCOADS_MATCH_URL` | Địa chỉ API do TelcoAds cấp cho từng môi trường, có dạng `https://{{api-host}}/telco-ads/vt-segment/v1/match`. |
| `DSP_CLIENT_ID` | Mã DSP do TelcoAds cấp. Dùng làm `iss` trong JWS và CN của chứng chỉ. Khác với `clientId` trên website. |
| Khóa riêng `dsp-client.key` | DSP tự tạo khóa RSA 2048 bit và lưu trong hệ thống quản lý bí mật. Không đưa khóa vào mã nguồn hoặc nhật ký. |
| Chứng chỉ `dsp-client.pem` | TelcoAds ký yêu cầu cấp chứng chỉ (CSR) của DSP và đăng ký chứng chỉ theo mã DSP. |
| Danh mục segment | Viettel cung cấp cho DSP. |

#### Tạo và cấp chứng chỉ DSP

1. DSP tạo khóa riêng và CSR trên máy chủ của mình. Đặt trường CN bằng mã DSP đã được cấp.

   ```bash
   openssl req -newkey rsa:2048 -nodes -subj "/CN={{dsp-client-id}}" \
     -keyout dsp-client.key -out {{dsp-client-id}}.csr
   ```

   Chỉ gửi tệp `{{dsp-client-id}}.csr` cho TelcoAds. Giữ tệp `dsp-client.key` trên máy chủ DSP.

2. TelcoAds ký CSR, đăng ký chứng chỉ có thời hạn 365 ngày cho mã DSP rồi gửi lại hai tệp `dsp-client.pem` và `ca.pem`.
3. DSP kiểm tra chứng chỉ do đúng CA ký và khớp với khóa riêng. Nếu lệnh `diff` không hiển thị khác biệt, chứng chỉ và khóa khớp nhau.

   ```bash
   openssl verify -purpose sslclient -CAfile ca.pem dsp-client.pem
   openssl x509 -in dsp-client.pem -noout -subject -enddate
   diff <(openssl x509 -in dsp-client.pem -noout -pubkey) <(openssl pkey -in dsp-client.key -pubout)
   ```

4. Gọi thử API với một mã `sid` bất kỳ dạng `a.b.c.d.e`. HTTP 400 `SID_INVALID` cho biết chữ ký đã được chấp nhận. Nếu nhận HTTP 401 `CALLER_UNAUTHORIZED`, kiểm tra chữ ký và thông tin đăng ký.

Khi gia hạn hoặc thay khóa, DSP gửi CSR mới trước khi chứng chỉ cũ hết hạn. TelcoAds duy trì cả hai chứng chỉ cho đến khi DSP chuyển sang khóa mới và thông báo gỡ chứng chỉ cũ. Nếu nghi ngờ lộ khóa riêng, hãy yêu cầu TelcoAds khóa mã DSP ngay.

### 2. Gửi sid và danh sách nhóm đối tượng mục tiêu

Máy chủ DSP chỉ gọi API khi yêu cầu quảng cáo có `sid` và chiến dịch có nhóm mục tiêu. Nếu thiếu một trong hai, bỏ qua bước này. Không gọi từ trình duyệt.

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
| `requested_smg_ids` | array&lt;string&gt; | Có | Danh sách mã nhóm cần đối chiếu. Mảng phải có ít nhất một mã và mọi mã đều phải có trong danh mục. |

#### Tạo JWS

JWS có dạng rút gọn `base64url(header).base64url(claims).base64url(signature)`. Khi mã hóa Base64url, bỏ dấu `=` ở cuối.

| Phần | Nội dung |
|---|---|
| header | `{"alg":"RS256"}` |
| claims | `{"iss":"{{dsp-client-id}}","aud":"telcoad-match","iat":<now>,"exp":<now+60>,"bh":"<base64url(SHA-256(body))>"}` |
| signature | Dùng `dsp-client.key` để ký chuỗi `base64url(header) + "." + base64url(claims)` theo thuật toán RSASSA-PKCS1-v1_5 với SHA-256. |

- `bh` là giá trị SHA-256 của phần thân yêu cầu. Chỉ tạo phần thân một lần, tính giá trị băm rồi gửi nguyên dãy byte đó.
- `exp` cách `iat` tối đa 60 giây. TelcoAds từ chối yêu cầu nếu giờ máy chủ DSP lệch hơn 30 giây. Ký riêng từng yêu cầu.
- Khi nhận mã chuyển hướng 3xx, không chuyển tiếp header `Authorization`.
- Không ghi `sid`, JWS hoặc khóa vào nhật ký. Không gửi các giá trị này cho bên thứ ba.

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

Mảng `matched_smg_ids` rỗng vẫn là kết quả hợp lệ. Người dùng không thuộc nhóm nào trong danh sách đã gửi. DSP tiếp tục chọn quảng cáo mà không dựa vào các nhóm này.

### Xử lý lỗi và thử lại

Dùng `error_code` để xác định cách xử lý. Nội dung mô tả trong `error_message` có thể thay đổi.

| HTTP | `error_code` | Nguyên nhân thường gặp | Xử lý |
|---|---|---|---|
| 400 | `INVALID_INPUT` | JSON không hợp lệ, thiếu `sid` hoặc `requested_smg_ids`, mã nhóm sai định dạng hoặc không có trong danh mục. | Sửa dữ liệu trước khi gửi lại. |
| 400 | `SID_INVALID` | `sid` của dịch vụ Khử định danh sai định dạng hoặc đã bị sửa. | Không gửi lại. |
| 401 | `CALLER_UNAUTHORIZED` | Thiếu hoặc sai JWS, sai `iss`, `aud`, `bh`, lệch giờ, chứng chỉ chưa đăng ký hoặc hết hạn, mã DSP bị khóa. | Kiểm tra khóa, chứng chỉ và giờ hệ thống. Không gửi lại. |
| 401 | `UNAUTHORIZED` | `sid` của Định danh qua VAAA sai hoặc đã bị sửa. | Không gửi lại. |
| 403 | `CALLER_UNAUTHORIZED` | Mã đã đăng ký nhưng không có vai trò DSP. | Liên hệ TelcoAds. |
| 404 hoặc 401 | `SID_NOT_FOUND` | `sid` hết hạn. Khử định danh trả 404, Định danh qua VAAA trả 401. | Không thể đối chiếu nhóm đối tượng. |
| 404 | `HASHID_NOT_FOUND` | Dịch vụ Định danh qua VAAA không còn dữ liệu của `sid`. | Không thể đối chiếu nhóm đối tượng. |
| 429 | `RATE_LIMITED` | DSP đã vượt giới hạn số lượt gọi. | Giới hạn số lần thử lại và tăng dần thời gian chờ. |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống hoặc gián đoạn dữ liệu nhóm đối tượng. | Giới hạn số lần thử lại. Nếu vẫn gặp lỗi, chọn quảng cáo không cá nhân hóa. |

Chỉ thử lại khi gặp `RATE_LIMITED` hoặc `INTERNAL_ERROR`, tối đa 2 đến 3 lần. Chọn thời gian chờ ngẫu nhiên quanh các mốc 100, 300 và 900 ms. Dừng ngay nếu không còn đủ thời gian xử lý quảng cáo.

## Nâng cấp từ v3.0, v3.1

| Hạng mục | v3.0, v3.1 | v4.0 |
|---|---|---|
| Tệp SDK | `telcoads-live-sdk.min.js` | Cùng tên tệp, nội dung mới, `integrity` mới |
| `mode`, `numberSource`, `partnerId` | Chọn cách định danh | SDK bỏ qua nếu vẫn khai báo. |
| `endpoint` | Kết thúc bằng `/identify` hoặc `/ident` | Kết thúc bằng `/ident`. SDK tự đổi đuôi `/identify`. |
| API SDK gọi | `POST /identify` hoặc `GET /ident` theo mã tích hợp | Chỉ `GET /ident` |
| Phản hồi qua VAAA | `sid`, kèm `ttl` hoặc `expire_time` | `ident_token`, kèm `ttl` |
| `negativeTtlS` | Chỉ hai dịch vụ qua VAAA (từ v3.1) | Cả ba dịch vụ |
| `inspect().source` | `POST /identify (VAAA)`, `GET /ident (VTNET)` | `GET /ident` |
| Khi chuyển dịch vụ | Cần lấy mã nhúng mới | Giữ nguyên mã nhúng |
| `getSid()`, cách gắn `sid`, CSP | — | Không đổi |

**Website**

1. Nhận mã tích hợp mới từ đầu mối TelcoAds.
2. Thay thẻ tải SDK và lệnh `init()` cũ bằng mã nhúng mới. Giữ nguyên `siteId` của website.
3. [Kiểm tra lại trên website](#tự-kiểm-tra-sau-khi-tích-hợp).

Nếu muốn giữ lệnh `init()` cũ, hãy cập nhật cả `src` và `integrity`. Trình duyệt sẽ chặn tệp SDK mới nếu vẫn dùng giá trị `integrity` cũ. Ở lần gọi đầu tiên sau khi nâng cấp, SDK bỏ mã `sid` đã lưu và thực hiện định danh lại một lần.

Website chưa nâng cấp vẫn có thể dùng SDK cũ nếu Publisher chưa chuyển dịch vụ.

**Máy chủ DSP**

DSP đang dùng `POST /api/v1/matching/deidentified` cần chuyển sang `POST /v1/match`. Liên hệ đầu mối TelcoAds để thống nhất thời điểm chuyển đổi.

| Hạng mục | `/api/v1/matching/deidentified` | `/v1/match` |
|---|---|---|
| Xác thực | mTLS, `X-Client-Id`, `X-Client-Secret` | [Chữ ký JWS](#tạo-jws) trong header `Authorization` |
| Danh sách nhóm mục tiêu | `segment_ids` | `requested_smg_ids` |
| Danh sách nhóm phù hợp | `data.matched_segment_ids` | `matched_smg_ids` |

1. [Đăng ký chứng chỉ DSP](#tạo-và-cấp-chứng-chỉ-dsp) với TelcoAds.
2. Ký từng yêu cầu bằng JWS và đổi tên các trường theo bảng trên.
3. Kiểm tra cả trường hợp có nhóm phù hợp và trường hợp kết quả là mảng rỗng.

## Nâng cấp từ Web SDK v2.0.1

| Hạng mục | v2.0.1 | v4.0 |
|---|---|---|
| Tệp SDK | `telcoads-sdk-v2.min.js` | `telcoads-live-sdk.min.js`. Dùng địa chỉ tải và `integrity` trong mã nhúng mới. |
| Tham số bắt buộc | `siteId`, `clientId`. `identUrl` tùy chọn | `siteId`, `clientId`, `endpoint` |
| `authTimeoutMs` | Mặc định 8000 | Đổi thành `vtnetTimeoutMs`, mặc định 120000 |
| `debug` | Có | Thay bằng `TelcoAdsLive.inspect()` |
| Thời hạn trong kết quả | `expire_time` (giây Unix) | `ttl` (số giây còn lại) |
| Thời hạn của `sid` | 300 giây | [Tùy dịch vụ](#so-sánh-ba-dịch-vụ) |
| Đối chiếu nhóm đối tượng (DSP) | `POST /v1/match`, Basic Auth | `POST /v1/match`, [chữ ký JWS](#tạo-jws) |
| Danh mục segment (DSP) | `GET /v1/segments` | Viettel cung cấp cho DSP |

1. Gỡ thẻ tải `telcoads-sdk-v2.min.js` và đoạn `init()` cũ.
2. Làm theo [hướng dẫn tích hợp website](#tích-hợp-website-với-web-sdk) và kiểm tra [CSP](#cấu-hình-csp).
3. Đề nghị DSP [đăng ký cấp chứng chỉ](#tạo-và-cấp-chứng-chỉ-dsp) và ký từng yêu cầu bằng JWS.

## Tra cứu cấu hình SDK

### Tham số `init()`

Ba tham số đầu là bắt buộc. Giữ mặc định cho các tham số còn lại nếu Viettel không có yêu cầu khác.

| Tham số | Bắt buộc | Mặc định | Mô tả |
|---|---|---|---|
| `siteId` | Có | — | Mã website do bạn đặt. Không chứa ký tự `~`. |
| `clientId` | Có | — | Mã Publisher do Viettel cấp. Giữ nguyên. |
| `endpoint` | Có | — | Giữ nguyên địa chỉ HTTPS của API định danh, kết thúc bằng `/ident`. Chỉ dùng `http://localhost` khi phát triển. |
| `channelType` | Không | `website` | `website` hoặc `app` (trang mở trong WebView của ứng dụng). |
| `timeoutMs` | Không | `15000` | Thời gian chờ tối đa của yêu cầu `/ident`, tính bằng ms. |
| `negativeTtlS` | Không | `60` | Số giây SDK tạm ngừng gửi yêu cầu sau HTTP 404, HTTP 401 hoặc `no_match`. Áp dụng cho cả ba dịch vụ. |
| `vtnetTimeoutMs` | Không | `120000` | Chỉ với Khử định danh qua VTNET. Thời gian chờ tối đa kết quả từ cổng xác thực, tính bằng ms. |
| `popup` | Không | `false` | Chỉ dùng với VTNET. `false` mở iframe ẩn. `true` mở cửa sổ riêng và yêu cầu gọi `getSid()` khi người dùng nhấp hoặc chạm. |
| `onAuthUrl` | Không | — | Chỉ dùng khi `popup: true`. Hàm nhận URL cổng xác thực khi cửa sổ bật lên bị chặn. |
| `apiKey` | Không | — | Khóa của gói dịch vụ API Gateway. Chỉ khai báo khi Viettel cấp. Đây là giá trị công khai, không phải mật khẩu. |

Hàm `init()` báo lỗi `TypeError` nếu thiếu tham số bắt buộc, `endpoint` không dùng HTTPS hoặc không kết thúc bằng `/ident` (hay `/identify`), `siteId` chứa `~` hoặc `channelType` nhận giá trị khác `website` và `app`. Nếu cấu hình được lấy từ nguồn động, hãy đặt `init()` trong khối `try/catch`.

### Cấu hình CSP

Phần này chỉ áp dụng cho website dùng CSP.

| Chỉ thị | Giá trị | Dùng để |
|---|---|---|
| `script-src` | Máy chủ lưu SDK hoặc `'self'` khi tự lưu trữ | Cho phép tải SDK. Nếu viết `init()` trực tiếp trong HTML, hãy dùng nonce hoặc giá trị băm. Cũng có thể chuyển lệnh này sang tệp `.js` riêng. |
| `connect-src` | Máy chủ định danh TelcoAds (tên miền trong `endpoint`) | Gọi `/ident`, `/ident/result` |
| `frame-src` | Cổng xác thực của nhà mạng và máy chủ định danh TelcoAds do Viettel cung cấp cho từng môi trường | Mở iframe ẩn để xác thực qua VTNET. |

```
Content-Security-Policy:
  script-src 'self' https://{{cdn-host}} 'nonce-{{page-nonce}}';
  connect-src 'self' https://{{api-host}};
  frame-src https://{{auth-host}} https://{{api-host}};
```

Nên khai báo sẵn `frame-src` để không phải sửa CSP khi chuyển sang VTNET. Nếu thiếu `frame-src`, trình duyệt chặn iframe và `getSid()` chỉ trả `null` sau khi hết `vtnetTimeoutMs`.

### Hành vi SDK

- **Lưu mã.** SDK lưu `sid` trong `localStorage` với khóa `telcoads:sid` để các trang cùng tên miền có thể dùng lại. SDK ngừng dùng mã trước khi hết hạn 5 giây rồi định danh lại. Khi `siteId`, `clientId`, `endpoint`, `channelType` hoặc `apiKey` thay đổi, SDK bỏ mã cũ. Nếu trình duyệt chặn `localStorage`, SDK chỉ lưu mã trong bộ nhớ của trang hiện tại.
- **Gọi đồng thời.** Khi nhiều vị trí quảng cáo cùng gọi `getSid()`, SDK chỉ gửi một yêu cầu định danh.
- **Tạm ngừng gửi yêu cầu.** Sau HTTP 404, 401 hoặc `no_match`, SDK ngừng gọi máy chủ trong `negativeTtlS` giây và trả `null` ngay. Nếu tải lại trang, SDK sẽ thử lại ngay. SDK không áp dụng thời gian chờ này với lỗi 429, 5xx, mất mạng hoặc hết thời gian chờ.
- **HTTPS.** Với dịch vụ Khử định danh qua VTNET, máy chủ trả HTTP 400 nếu trang dùng `http://`, ngoại trừ `http://localhost`.
- **Bảo mật.** Chỉ gửi `sid` cho đối tác Adtech hoặc DSP đã ký hợp đồng. Không ghi `sid` vào nhật ký công khai.

## API định danh — GET /ident

SDK tự gọi API này. Đối tác có thể dùng thông tin dưới đây để kiểm tra tích hợp và tra cứu khi có sự cố. Máy chủ chọn dịch vụ theo `client_id` và lấy IP từ kết nối, không nhận IP do trang gửi.

```
GET {{TELCOADS_BASE_URL}}/ident?site_id={{site-id}}&client_id={{publisher-client-id}}&nonce={{nonce}}&channel_type=website
```

| Header | Bắt buộc | Mô tả |
|---|---|---|
| `Origin` | Có, trình duyệt tự thêm | Nguồn của trang gọi SDK. VTNET yêu cầu HTTPS và chỉ trả kết quả cho đúng nguồn đã gửi yêu cầu. |
| `X-Gravitee-Api-Key` | Khi Viettel cấp | Khoá gói dịch vụ API Gateway. SDK gửi khi có tham số `apiKey`. |

| Tham số trên URL | Bắt buộc | Điều kiện | Mô tả |
|---|---|---|---|
| `site_id` | Có | Không rỗng, không chứa ký tự `~` | Mã website Publisher. |
| `client_id` | Có | Tài khoản Publisher đang hoạt động và đã được kích hoạt dịch vụ | Mã Publisher do TelcoAds cấp. |
| `nonce` | Có | Đúng 24 ký tự thập lục phân | SDK tạo mã ngẫu nhiên cho mỗi lượt để xác định kết quả thuộc đúng phiên. VAAA trả lại giá trị này mà không kiểm tra. |
| `channel_type` | Không | `website` hoặc `app` | Kênh truy cập. Bỏ trống là `website`. |

### Phản hồi thành công — 200 OK

Mọi phản hồi có header `Cache-Control: no-store`.

**Dạng 1 — Có trường `status`.** Máy chủ trả ngay kết quả. Cả hai dịch vụ VAAA đều dùng dạng này. VTNET dùng dạng này nếu `sid` đã cấp còn hạn hoặc hệ thống đã xác định rằng không thể nhận diện thuê bao.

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
| `status` | string | `ok` khi định danh thành công. `no_match` khi không nhận diện được thuê bao (chỉ áp dụng cho VTNET). `error` khi có lỗi xử lý, xem `error_code`. `pending` chỉ xuất hiện trong phản hồi của `/ident/result`. |
| `ident_token` | string | Chỉ có khi `status = ok`. Đây chính là `sid`. |
| `ttl` | integer | Chỉ có khi `status = ok`. Số giây `sid` còn hiệu lực tại thời điểm trả. |
| `nonce` | string | Giá trị `nonce` SDK đã gửi. |
| `error_code`, `error_message` | string | Chuỗi rỗng khi không có lỗi. |
| `request_id` | string | Mã giúp TelcoAds tra cứu yêu cầu khi hỗ trợ đối tác. |

**Dạng 2 — Không có `status`.** Chỉ áp dụng khi dịch vụ Khử định danh qua VTNET cần xác thực qua cổng nhà mạng.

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
| `authorize_url` | string | Địa chỉ cổng xác thực để SDK mở trong iframe ẩn. Địa chỉ này phải được mở ngay và chỉ dùng được một lần. |
| `state_id` | string | Mã phiên định danh, dùng cho `GET /ident/result`. |
| `expire_in` | integer | Số giây phiên định danh còn hiệu lực (120). |

Sau khi xác thực, TelcoAds gửi kết quả về trang qua `postMessage`. Dữ liệu có cấu trúc như dạng 1. SDK chỉ chấp nhận thông điệp đến từ đúng máy chủ TelcoAds và có `nonce` khớp với phiên hiện tại.

### Bảng mã lỗi GET /ident

Trong mọi trường hợp dưới đây, `getSid()` trả `null`. Website gửi yêu cầu quảng cáo không kèm `sid`.

| HTTP | `error_code` | Nguyên nhân thường gặp | Xử lý |
|---|---|---|---|
| 400 | `INVALID_INPUT` | Thiếu hoặc sai `site_id` (chứa `~`), sai `channel_type`. Với VTNET, `nonce` sai định dạng hoặc trang không dùng HTTPS. | Sửa lỗi tích hợp trước khi gửi lại. |
| 401 | `UNAUTHORIZED` | Thiếu hoặc sai `client_id`, tài khoản bị tạm dừng, không có quyền Publisher hoặc chưa bật dịch vụ. | Kiểm tra `clientId` và liên hệ Viettel. SDK tạm dừng `negativeTtlS` giây. |
| 404 | `IDENTIFY_FAILED` | VAAA không nhận diện được thuê bao qua Wi-Fi hoặc ngoài mạng Viettel. | Kết quả bình thường. SDK tạm dừng `negativeTtlS` giây. |
| 404 | `VTNET_DISABLED` | Viettel chưa bật xác thực qua VTNET trong môi trường đang dùng. | Liên hệ Viettel. |
| 429 | `RATE_LIMIT_EXCEEDED` | Vượt giới hạn số lượt xác thực qua VTNET. | SDK thử lại ở lần gọi sau. |
| 500 | `INTERNAL_ERROR` | Hệ thống gặp lỗi. | SDK thử lại ở lần gọi tiếp theo. Nếu lỗi kéo dài, gửi `request_id` cho Viettel. |
| 503 | `SIGNAL_TIMEOUT`, `OVER_TPS` | Hệ thống nhận diện thuê bao qua VAAA phản hồi chậm hoặc quá tải. | SDK thử lại ở lần gọi tiếp theo. |
| 503 | `DCR_UNAVAILABLE` | Khử định danh qua VAAA tạm thời không truy cập được dữ liệu nhóm đối tượng. | SDK thử lại ở lần gọi sau. |
| 503 | `KDD_UNAVAILABLE` | Dịch vụ Khử định danh của Publisher chưa sẵn sàng hoặc đã bị thu hồi. | Liên hệ Viettel. |

Với dịch vụ Khử định danh qua VTNET, nếu xảy ra lỗi sau bước xác thực qua cổng nhà mạng, TelcoAds gửi kết quả về trang với `status = error`.

| `error_code` | Nguyên nhân thường gặp |
|---|---|
| `VTNET_TIMEOUT`, `VTNET_AUTH_FAILED`, `VTNET_BAD_RESPONSE` | Cổng xác thực phản hồi chậm, từ chối hoặc trả dữ liệu không hợp lệ. |
| `DCR_UNAVAILABLE` | Hệ thống dữ liệu segment tạm gián đoạn. |
| `STATE_INVALID` | Mạng truy cập hoặc cấu hình đối tác đã đổi so với lúc mở phiên. |
| `KDD_UNAVAILABLE`, `INVALID_INPUT`, `INTERNAL_ERROR` | Dịch vụ chưa sẵn sàng, phản hồi xác thực thiếu dữ liệu hoặc lỗi hệ thống. |

### Lấy kết quả dự phòng — GET /ident/result

SDK tự gọi API dự phòng này khi trang không nhận được `postMessage` trong quá trình Khử định danh qua VTNET. Máy chủ lưu kết quả trong 60 giây và chỉ cho phép đọc một lần. Yêu cầu phải có cùng nguồn (Origin) và `nonce` với yêu cầu mở phiên.

```
GET {{TELCOADS_BASE_URL}}/ident/result?state_id={{state-id}}&nonce={{nonce}}
```

Phản hồi có cấu trúc như dạng 1 ở trên. Nếu `status` là `pending`, kết quả chưa sẵn sàng và SDK cần kiểm tra lại sau. Nếu `status = error`, máy chủ trả mã HTTP tương ứng với lỗi và vẫn giữ nguyên cấu trúc của phần thân phản hồi.

| HTTP | `error_code` | Nguyên nhân |
|---|---|---|
| 400 | `INVALID_INPUT` | `state_id` hoặc `nonce` sai định dạng, hoặc yêu cầu thiếu Origin hợp lệ. |
| 400 | `STATE_INVALID` | Nguồn gửi yêu cầu hoặc `nonce` không khớp với phiên đã mở. |
| 400 | `STATE_EXPIRED` | Phiên quá hạn hoặc kết quả đã được đọc. |

## API định danh — POST /identify

SDK v4.0 không gọi API này. TelcoAds duy trì API để các website dùng SDK v3.1 với hai dịch vụ VAAA tiếp tục hoạt động. Các tích hợp mới dùng `GET /ident`.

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

Phản hồi HTTP 200 vẫn giữ cấu trúc cũ. Máy chủ trả `sid` kèm `ttl` với dịch vụ Khử định danh qua VAAA hoặc `expire_time` tính bằng giây Unix với dịch vụ Định danh qua VAAA. Hai trường `puid` và `eid` luôn có giá trị `null`. Xem các lỗi của VAAA trong [bảng mã lỗi GET /ident](#bảng-mã-lỗi-get-ident). TelcoAds từ chối yêu cầu gọi API này nếu Publisher sử dụng dịch vụ Khử định danh qua VTNET.

## Tình huống thường gặp

**Cấu hình theo dịch vụ.** Publisher không cần xác định trước dịch vụ đang dùng. Nếu website áp dụng [CSP](#cấu-hình-csp), chỉ cần lưu ý chỉ thị `frame-src`.

**SDK trả `null` khi thử trên máy tính.** Máy tính thường kết nối qua Wi-Fi hoặc mạng dây. Hãy thử trên điện thoại dùng 4G/5G Viettel.

**SDK vẫn trả `null` sau khi chuyển từ Wi-Fi sang 4G.** SDK đang tạm ngừng gửi yêu cầu trong 60 giây. Tải lại trang rồi thử lại.

**Cổng xác thực chạy ẩn.** Người dùng không thấy cửa sổ xác thực vì SDK mở cổng trong iframe ẩn, trừ khi website đặt `popup: true`.

**Dùng lại mã giữa các lần hiển thị quảng cáo.** SDK dùng lại `sid` còn hạn mà không cần gọi máy chủ, kể cả khi người dùng chuyển trang trong cùng tên miền. Mỗi tên miền con lưu mã riêng.

**Tốc độ hiển thị trang.** SDK không làm chậm trang nếu website hiển thị nội dung ngay mà không đợi `getSid()` và có đặt giới hạn thời gian chờ cho yêu cầu quảng cáo.

**Tích hợp trong WebView.** Trang cần chạy trên HTTPS, bật JavaScript và DOM storage. Đặt `channelType: 'app'`. Dịch vụ Khử định danh qua VTNET không hỗ trợ trang mở từ tệp trong ứng dụng (`file://`).

**Gọi API định danh.** Nên dùng SDK thay vì gọi trực tiếp `GET /ident`. SDK đã xử lý iframe ẩn, kiểm tra nguồn thông điệp, lưu `sid` và giới hạn số lần gọi.
