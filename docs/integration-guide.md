# Tích hợp TelcoAds trên website và backend DSP

Web SDK **v3.0.0** · Tài liệu 3.1 · 21/12/2026 · [English](integration-guide.en.md)

TelcoAds giúp nền tảng mua quảng cáo kiểm tra một lượt truy cập có phù hợp với nhóm đối tượng của chiến dịch hay không. Website lấy mã khử định danh (`sid`) từ SDK và chuyển mã cho nền tảng này. Nếu chưa có mã, website vẫn gửi yêu cầu quảng cáo như bình thường.

| Bạn phụ trách | Việc cần làm | Bắt đầu từ |
|---|---|---|
| Website (Publisher) | Nhúng SDK, lấy `sid` và chuyển cho nền tảng quảng cáo | [Tích hợp website](#tích-hợp-website-với-web-sdk) |
| Máy chủ của nền tảng mua quảng cáo (DSP) | Dùng `sid` để kiểm tra người dùng thuộc nhóm đối tượng nào trong danh sách mục tiêu | [Tích hợp backend](#tích-hợp-backend-với-telcoads-api) |
| Hệ thống đang dùng v2.0.1 | Thay mã nhúng và chuyển API trên backend | [Nâng cấp lên v3](#nâng-cấp-từ-web-sdk-v201) |

Tra cứu nhanh · [Kiểm thử](#tự-kiểm-tra-sau-khi-tích-hợp) · [Chẩn đoán lỗi](#tìm-nguyên-nhân-khi-không-có-sid) · [Cấu hình SDK](#tra-cứu-cấu-hình-sdk) · [API định danh](#đặc-tả-api-định-danh)

## Tổng quan

Ví dụ, một chiến dịch nhắm tới ba nhóm đối tượng (segment) có mã `SEG-1001`, `SEG-1002` và `SEG-1003`.

1. **Website** gọi `TelcoAds.getSid()`. Nếu nhận được một chuỗi `sid`, website đính kèm chuỗi đó vào yêu cầu quảng cáo gửi DSP.
2. **Backend DSP** gửi `sid` cùng ba mã nhóm mục tiêu cho TelcoAds.
3. **TelcoAds** trả về `["SEG-1003"]` nếu chỉ nhóm thứ ba khớp và đang hoạt động. DSP dùng kết quả này để chọn quảng cáo.

`sid` là mã khử định danh có thời hạn. TelcoAds mã hoá thông tin nhóm đối tượng và thời hạn trong mã này. Website và DSP chuyển nguyên chuỗi, không cần giải mã. Các API không trả về số thuê bao.

**Nếu không có `sid`**, website vẫn gửi yêu cầu quảng cáo. DSP bỏ qua bước kiểm tra nhóm và có thể phục vụ quảng cáo không cá nhân hoá. **Nếu đã có `sid` nhưng danh sách khớp rỗng**, DSP đã kiểm tra thành công và không có nhóm mục tiêu nào khớp. Cả hai trường hợp đều không cần gọi lại cho cùng lượt quảng cáo.

## Tích hợp website với Web SDK

### 1. Lấy mã nhúng cho website

Vào **TelcoAds Portal → Quản lý đối tác → Cấu hình dịch vụ → Cấp SDK**. Sao chép mã tích hợp của Publisher. Nếu chưa có quyền truy cập, hãy đề nghị đầu mối Viettel cung cấp mã nhúng cho đúng môi trường.

Trước khi dán mã, kiểm tra ba điểm sau.

- Trang chạy trên HTTPS. Khi phát triển ở máy cá nhân, có thể dùng `http://localhost`. Không mở trực tiếp tệp HTML bằng `file://`.
- Nếu trang dùng Content Security Policy (CSP), cho phép các máy chủ trong [bảng cấu hình CSP](#cấu-hình-csp).
- Thống nhất với DSP tên và vị trí trường chứa `sid` trong yêu cầu quảng cáo. TelcoAds không quy định trường này.

### 2. Nhúng SDK và khởi tạo một lần

Dán mã Portal trước đoạn mã gọi SDK, chẳng hạn ngay trước `</body>`. SDK là một tệp JavaScript, không cần cài thư viện hay biên dịch. Nếu đã dán mã Portal, **không dán thêm ví dụ bên dưới**.

Ví dụ này giúp bạn đối chiếu các trường. Các giá trị trong `{{...}}` phải lấy từ Portal.

```html
<script src="https://{{cdn-host}}/telcoads-live-sdk.min.js"
        integrity="sha384-{{sri-from-portal}}"
        crossorigin="anonymous"></script>
<script>
  TelcoAds.init({
    mode: 'kdd',
    partnerId: '{{data-vendor-id}}',
    siteId: '{{site-id}}',
    clientId: '{{publisher-client-id}}',
    endpoint: 'https://{{api-host}}/identify'
  });
</script>
```

- `clientId` xác định Publisher. `siteId` phân biệt từng website của Publisher, ví dụ trang tin và trang thể thao. Không dùng ký tự `~` trong `siteId`.
- `partnerId` là mã đơn vị cung cấp dữ liệu nhóm đối tượng (Data Vendor). Giữ nguyên `partnerId`, `mode`, `endpoint`, địa chỉ tải SDK và `integrity` theo Portal. Đuôi `/identify` là hợp lệ, SDK tự gọi `GET /ident`.
- Nếu tự lưu trữ SDK, dùng [đúng tệp phát hành](../dist/telcoads-live-sdk.min.js) và giữ nguyên `integrity` để trình duyệt kiểm tra nội dung tệp.

Thông tin xác thực của DSP chỉ dùng trên backend. Không đưa khoá bí mật hay chứng chỉ của DSP vào mã website.

### 3. Gắn sid vào yêu cầu quảng cáo

`getSid()` trả về một Promise. Khi có kết quả, bạn nhận được một chuỗi hoặc `null`. SDK không tự gửi yêu cầu quảng cáo cho DSP.

Ví dụ dưới đây giả sử DSP nhận trường `sid` ở cấp ngoài cùng. Website cho phép chờ tối đa **200 ms** trước khi gửi quảng cáo. Đây là thời gian minh hoạ, hãy chọn giới hạn phù hợp với hệ thống của bạn.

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
    // SDK không tải được. Vẫn gửi yêu cầu quảng cáo bên dưới.
  }
  return sendAdRequest(request);
}

requestAd('banner-top');
```

Thay `sendAdRequest` bằng hàm gửi quảng cáo hiện có và dùng cấu trúc mà DSP yêu cầu. Tạo yêu cầu mới cho mỗi lượt để tránh gửi lại mã cũ.

| Kết quả khi đến lúc gửi | Dữ liệu gửi DSP trong ví dụ |
|---|---|
| Có mã kịp thời | `{"slotId":"banner-top","sid":"{{opaque-sid}}"}` |
| SDK trả `null`, chưa trả kịp hoặc không tải được | `{"slotId":"banner-top"}` |

Hết 200 ms, website dừng chờ. SDK có thể tiếp tục chạy và lưu mã cho lượt sau. Không gửi lại quảng cáo khi mã về muộn. Với cấu hình mặc định, bạn có thể gọi `getSid()` sớm khi trang đã có `<body>` để tăng khả năng có mã kịp lúc. Không chặn hiển thị trang trong lúc chờ.

### Tự kiểm tra sau khi tích hợp

Có thể dùng [trang HTML mẫu](../examples/basic-website/index.html) để kiểm tra riêng bước lấy mã. Thay cấu hình mẫu bằng mã Portal rồi mở trang qua HTTPS. Để kiểm tra cả bước gửi quảng cáo, mở **DevTools → Network** trên website đã tích hợp và xem nội dung yêu cầu gửi DSP.

TelcoAds hỗ trợ nhận diện thuê bao di động Viettel đang dùng dữ liệu di động Viettel tại Việt Nam. Khi đổi mạng để thử, hãy xoá mã đã lưu trên **trang thử nghiệm** rồi tải lại trang. Nếu bỏ qua bước này, SDK có thể trả mã cũ mà không gọi mạng.

```js
localStorage.removeItem('telcoads:sid');
location.reload();
```

| Cách thử | Kết quả cần kiểm tra |
|---|---|
| Tắt Wi-Fi, dùng 4G/5G Viettel tại Việt Nam, mở trang lần đầu | Có `GET /ident`. Khi nhận diện thành công, SDK trả một chuỗi. Mặc định không có cửa sổ bật lên. |
| Gọi lại `getSid()` trên cùng trang khi mã còn trong bộ nhớ đệm | Nhận lại cùng mã, không có yêu cầu định danh mới. `inspect().source` là `cache`. |
| Xoá mã và thử qua Wi-Fi, mạng khác hoặc từ ngoài Việt Nam | Khi nhận `no_match`, SDK trả `null`. Website vẫn gửi quảng cáo, không có trường `sid`. |
| Giả lập mạng chậm hơn giới hạn chờ của website | Mỗi vị trí quảng cáo chỉ gửi một yêu cầu cho lượt này, kể cả khi mã về sau. |

### Tìm nguyên nhân khi không có sid

Sau khi `getSid()` hoàn tất, chạy đoạn sau trong Console để xem kết quả gần nhất mà không in mã người dùng.

```js
const { source, status, body, error } = TelcoAdsLive.inspect();
console.table({ source, httpStatus: status, result: body?.status,
                error, requestId: body?.request_id });
```

| Dấu hiệu | Cách xử lý |
|---|---|
| `TelcoAds is not defined` | Kiểm tra thứ tự thẻ script, địa chỉ tải, `integrity` và lỗi CSP trong Console. |
| `init()` báo `TypeError` | Đối chiếu [tham số khởi tạo](#tham-số-init) với mã Portal. Nếu lấy cấu hình động, bọc `init()` trong `try/catch` để lỗi cấu hình không làm dừng mã quảng cáo. |
| `source` là `cache` | SDK dùng lại mã đã lưu. Các trường HTTP có thể thuộc lần gọi trước. |
| `error` là `ORIGIN_KHONG_HOP_LE` | Kiểm tra HTTPS hoặc dùng `http://localhost` khi phát triển. SDK có thể dừng trước khi gửi yêu cầu. |
| HTTP 401, `UNAUTHORIZED` | Kiểm tra `clientId` của Publisher, môi trường và trạng thái kích hoạt. |
| `no_match` | Không nhận diện được thuê bao. Tiếp tục gửi quảng cáo không kèm mã. |
| HTTP 200 nhưng chưa có mã | Nếu có `authorize_url`, SDK còn chờ xác thực. Kiểm tra iframe, CSP và `/ident/result` trong Network. |
| Lỗi mạng, quá thời gian hoặc lỗi khác | Xem [bảng mã lỗi](#bảng-mã-lỗi-định-danh). Không tự tạo vòng lặp gọi `getSid()`. |

Khi cần hỗ trợ, gửi đầu mối TelcoAds mã `request_id` của yêu cầu gặp lỗi nếu có. Bạn có thể tìm mã này trong Network hoặc `body.request_id`. Không gửi toàn bộ kết quả `inspect()`, vì có thể chứa `sid` và cấu hình tích hợp.

## Tích hợp backend với TelcoAds API

### 1. Chuẩn bị kết nối

Backend DSP cần các thông tin sau từ Viettel. Dùng cùng một môi trường cho toàn bộ cấu hình. `DSP_CLIENT_ID` và `clientId` trên website là hai mã khác nhau.

| Thông tin | Cách sử dụng |
|---|---|
| `TELCOADS_DCR_BASE_URL` | Địa chỉ HTTPS của dịch vụ đối ứng segment (DCR), bỏ dấu `/` cuối. |
| `DSP_CLIENT_ID` và `DSP_CLIENT_SECRET` | Gửi qua hai header bên dưới. Lưu bí mật trong hệ thống quản lý bí mật. |
| Chứng chỉ client do TelcoAds cấp hoặc ký và khoá riêng | Cấu hình cho HTTP client trên backend để xác thực TLS hai chiều (mTLS). |
| Danh mục segment | Nhận qua kênh DCR. Chọn các mã mục tiêu của chiến dịch từ danh mục này. |

Không đưa thông tin bí mật vào URL, mã nguồn hoặc nhật ký. Không ghi `sid` vào nhật ký hay chuyển cho hệ thống phân tích bên thứ ba.

### 2. Gửi sid và danh sách nhóm mục tiêu

Nếu yêu cầu quảng cáo không có `sid` hoặc chiến dịch không có nhóm mục tiêu, bỏ qua bước này. Nếu có đủ dữ liệu, gọi API đối ứng segment từ backend qua mTLS. Thay các giá trị trong `{{...}}` bằng giá trị thực khi gửi.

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

Gửi JSON UTF-8 đến `{{TELCOADS_DCR_BASE_URL}}/api/v1/matching/deidentified`. Cả hai trường đều bắt buộc.

- `sid` là chuỗi còn hạn do website chuyển sang. Giữ nguyên giá trị nhận được từ `getSid()`.
- `segment_ids` là mảng chuỗi có ít nhất một phần tử. Mỗi mã có dạng `SEG-n` và phải tồn tại trong danh mục. Ba mã ở ví dụ trên chỉ dùng để minh hoạ.

### 3. Đọc kết quả và chọn quảng cáo

Khi thành công, TelcoAds trả HTTP 200 và `success: true`. Đọc mảng **`data.matched_segment_ids`**. Mỗi mã trong mảng phải đồng thời có trong `sid`, nằm trong danh sách bạn gửi và đang hoạt động.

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

Với kết quả này, DSP chỉ dùng `SEG-1003` để xét điều kiện của chiến dịch. `server_time` là thời điểm máy chủ xử lý yêu cầu.

| Kết quả | DSP làm gì tiếp theo? |
|---|---|
| `success: true`, có mã khớp | Xét các nhóm khớp theo điều kiện chiến dịch. |
| `success: true`, mảng rỗng `[]` | Không có nhóm mục tiêu phù hợp. Tiếp tục luồng quảng cáo không dùng các nhóm này. |
| `success: false` | Không có `data`. Xử lý theo `error_code` trong bảng dưới. Nội dung `error_message` có thể thay đổi. |

### Xử lý lỗi và retry

| HTTP | `error_code` | Nguyên nhân thường gặp | Xử lý |
|---|---|---|---|
| 400 | `INVALID_INPUT` | JSON sai, thiếu dữ liệu hoặc mã nhóm sai định dạng hay không tồn tại. | Sửa yêu cầu, không gửi lại cùng dữ liệu. |
| 400 | `SID_INVALID` | `sid` sai định dạng hoặc đã bị sửa đổi. | Không gửi lại. |
| 401 / 403 | `CALLER_UNAUTHORIZED` | Sai thông tin xác thực, chứng chỉ không khớp hoặc tài khoản thiếu quyền DSP. | Kiểm tra mã DSP, khoá bí mật, chứng chỉ và môi trường. Không gửi lại. |
| 403 | `PARTNER_NOT_ALLOWED` | Đối tác trong `sid` không hoạt động hoặc DSP không được phép đối ứng cho đối tác này. | Không gửi lại. Liên hệ TelcoAds. |
| 404 | `SID_NOT_FOUND` | `sid` đã hết hạn. | Bỏ qua bước đối ứng. Không gửi lại mã cũ. |
| 429 | `RATE_LIMITED` | Vượt giới hạn số lượt gọi của DSP. | Thử lại có giới hạn, tăng dần thời gian chờ. |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống. | Thử lại có giới hạn, tăng dần thời gian chờ. Không thành công thì dùng luồng không cá nhân hoá. |

Chỉ thử lại với `RATE_LIMITED` và `INTERNAL_ERROR` khi còn đủ thời gian xử lý quảng cáo. Ví dụ, thử lại tối đa ba lần, tăng dần thời gian chờ quanh 100, 300 và 900 ms, có thêm độ lệch ngẫu nhiên. Nếu sắp hết thời gian, dừng ngay và tiếp tục luồng quảng cáo không cá nhân hoá.

## Nâng cấp từ Web SDK v2.0.1

1. **Website** lấy mã mới từ Portal. Gỡ cả `telcoads-sdk-v2.min.js` và `init()` cũ trước khi nhúng `telcoads-live-sdk.min.js`. Hai phiên bản dùng chung biến toàn cục `TelcoAds`.
2. Giữ cách gọi `TelcoAds.getSid()`. Dùng `endpoint` của Portal thay cho `identUrl`. Nếu từng đặt `authTimeoutMs`, xem lại `vtnetTimeoutMs`. Bỏ `negativeTtlS` và `debug`. SDK v3 không lưu kết quả âm.
3. **DSP** chuyển từ `POST /v1/match` sang [API đối ứng qua mTLS](#tích-hợp-backend-với-telcoads-api). Nhận danh mục segment qua kênh DCR thay cho `GET /v1/segments`. Mã mới chứa sẵn nhóm đối tượng và thời hạn. Kết quả định danh dùng `ttl` (số giây còn lại) thay cho `expire_time` (thời điểm hết hạn).
4. Kiểm tra CSP và [thử lại trên website](#tự-kiểm-tra-sau-khi-tích-hợp). Xác nhận DSP nhận được mã mới và đọc được cả trường hợp có nhóm khớp lẫn mảng rỗng.

## Tra cứu cấu hình SDK

### Tham số `init()`

| Tham số | Bắt buộc | Mặc định | Mô tả |
|---|---|---|---|
| `siteId` | Có | — | Mã website. Không chứa ký tự `~`. |
| `clientId` | Có | — | Mã Publisher do TelcoAds cấp. Sai hoặc chưa kích hoạt sẽ nhận `401`. |
| `endpoint` | Có | — | URL máy chủ định danh, HTTPS, kết thúc bằng `/ident` hoặc `/identify` (theo mã nhúng Portal). SDK luôn gọi `GET /ident` trên máy chủ này. Đuôi `/identify` trong mã Portal không phải API `POST /identify` của SDK v1 đã ngừng. |
| `mode`, `partnerId` | Theo mã Portal | — | Giữ nguyên như mã tích hợp. |
| `channelType` | Không | `website` | `website` hoặc `app`. |
| `timeoutMs` | Không | `15000` | Thời gian chờ tối đa của request `/ident`. Quá thời gian SDK trả `null`. |
| `vtnetTimeoutMs` | Không | `120000` | Thời gian chờ tối đa kết quả xác thực qua cổng nhà mạng. Xem [Hành vi SDK](#hành-vi-sdk). |
| `popup` | Không | `false` | `false`: mở cổng xác thực trong iframe ẩn, không cần thao tác của người dùng. `true`: mở trong cửa sổ bật lên, khi đó phải gọi `getSid()` trong thao tác bấm. |
| `onAuthUrl` | Không | — | Chỉ dùng khi `popup: true`. Hàm nhận URL cổng xác thực khi trình duyệt chặn cửa sổ bật lên, để trang tự hiện liên kết cho người dùng bấm. |
| `apiKey` | Không | — | Khoá gói dịch vụ API Gateway do Viettel cấp (nếu có). Giá trị công khai, không phải mật khẩu. |

### Cấu hình CSP

Nếu website có CSP, thêm các máy chủ do Viettel cung cấp cho đúng môi trường vào các chỉ thị tương ứng.

| Chỉ thị | Máy chủ cần cho phép |
|---|---|
| `script-src` | Nơi tải tệp SDK |
| `connect-src` | Máy chủ định danh TelcoAds |
| `frame-src` | Cổng xác thực nhà mạng và máy chủ định danh TelcoAds |

### Hành vi SDK

- SDK lưu mã trong bộ nhớ của trang và trong `localStorage` với khoá `telcoads:sid`. Khi trình duyệt chặn lưu trữ, SDK vẫn dùng được bộ nhớ của trang.
- Viettel cấu hình thời hạn mã theo Publisher, từ 60 đến 86.400 giây, mặc định 300 giây. SDK dựa vào `ttl` và ngừng dùng mã trong bộ nhớ đệm trước hạn 5 giây. Lần gọi sau sẽ yêu cầu mã khi cần.
- SDK kiểm tra website, Publisher, địa chỉ định danh, kênh và khoá API trước khi dùng lại mã đã lưu. Nhiều vị trí quảng cáo gọi đồng thời trên cùng trang sẽ dùng chung một lần định danh.
- Khi định danh thất bại, SDK trả `null` và không lưu kết quả này. Lần gọi sau có thể phát sinh yêu cầu mới.
- Khi chưa có mã, thời gian chờ có thể gồm cả `timeoutMs` cho yêu cầu ban đầu và `vtnetTimeoutMs` cho bước xác thực. Phiên xác thực mặc định kéo dài 120 giây. Tăng thời gian chờ không kéo dài phiên.

## Đặc tả API định danh

Phần này giúp bạn đọc các yêu cầu trong tab Network. **SDK tự gọi cả hai API dưới đây.** Website chỉ cần gọi `getSid()`.

```mermaid
sequenceDiagram
    participant W as Website
    participant S as Web SDK
    participant T as TelcoAds
    participant G as Cổng nhà mạng
    W->>S: getSid()
    alt Còn mã trong bộ nhớ đệm
        S-->>W: sid
    else Cần định danh
        S->>T: GET /ident
        alt Có kết quả ngay
            T-->>S: ok hoặc no_match
        else Cần xác thực
            T-->>S: authorize_url và state_id
            S->>G: Mở iframe ẩn
            par Xác thực
                G-->>T: Chuyển hướng về TelcoAds
                T-->>S: postMessage
            and Lấy kết quả dự phòng
                S->>T: GET /ident/result
                T-->>S: pending hoặc kết quả
            end
        end
        S-->>W: sid hoặc null
    end
```

### API Định danh — GET /ident

Khi không dùng được mã trong bộ nhớ đệm, SDK gọi API này. Nếu máy chủ đã có mã còn hạn cho cùng Publisher và mạng truy cập, nó có thể trả mã ngay.

#### Endpoint

```
GET {{TELCOADS_BASE_URL}}/ident?site_id={{site-id}}&client_id={{publisher-client-id}}&nonce={{nonce}}&channel_type=website
```

`{{TELCOADS_BASE_URL}}` là máy chủ định danh trong tham số `endpoint` của mã tích hợp Portal, bỏ phần `/identify` hoặc `/ident` ở cuối. Ví dụ `endpoint` là `https://{{api-host}}/identify` thì `{{TELCOADS_BASE_URL}}` là `https://{{api-host}}`.

#### Header

| Tên | Bắt buộc | Ví dụ | Mô tả |
|---|---|---|---|
| `Origin` | Có (trình duyệt tự gắn) | `https://news.example.vn` | Trang gốc của Publisher, phải là HTTPS. Kết quả định danh chỉ trả về cho đúng trang gốc này. |
| `X-Gravitee-Api-Key` | Khi Viettel cấp | `{{api-key}}` | Khoá gói dịch vụ API Gateway. SDK gửi khi có tham số `apiKey`. |
| `Accept` | Khuyến nghị | `application/json` | Kiểu dữ liệu response mong muốn. |

#### Tham số query

| Trường | Kiểu | Bắt buộc | Điều kiện | Mô tả |
|---|---|---|---|---|
| `site_id` | string | Có | Không rỗng. Không chứa ký tự `~` | Mã website Publisher. |
| `client_id` | string | Có | Publisher đang hoạt động, có dịch vụ khử định danh nguồn VTNET | Mã Publisher được TelcoAds cấp. |
| `nonce` | string | Có | Đúng 24 ký tự hex | Mã ngẫu nhiên của phiên do SDK sinh, dùng để khớp kết quả với đúng phiên đã mở. |
| `channel_type` | string | Không | `website` hoặc `app` | Kênh truy cập. |

```
GET /ident?site_id=news.vn&client_id={{publisher-client-id}}&nonce=9f2c4a7be01d35c68a4b17e2&channel_type=website
```

#### Phản hồi thành công — 200 OK

Kiểm tra trường `status` để phân biệt hai dạng phản hồi.

**Dạng 1 — Không có `status`.** SDK cần mở cổng xác thực.

| Trường | Kiểu | Mô tả |
|---|---|---|
| `authorize_url` | string | Địa chỉ cổng xác thực để SDK mở trong iframe ẩn. Chỉ dùng một lần và phải mở ngay. |
| `state_id` | string | Mã phiên định danh, dùng cho `GET /ident/result`. |
| `expire_in` | integer | Số giây phiên định danh còn hiệu lực, mặc định 120. |
| `error_code` | string | Chuỗi rỗng khi thành công. |
| `error_message` | string | Chuỗi rỗng khi thành công. |
| `request_id` | string | Mã truy vết của request, gửi kèm khi cần TelcoAds hỗ trợ tra soát. |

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

**Dạng 2 — Có `status`.** Kết quả `ok` (đã có `sid` còn hạn) hoặc `no_match` được trả ngay. Cấu trúc giống mục [Kết quả định danh](#kết-quả-định-danh), không cần qua cổng xác thực.

#### Kết quả định danh

SDK chỉ nhận thông điệp từ đúng máy chủ TelcoAds, có đúng `source` và `nonce` của phiên. Sau khi cổng xác thực xử lý xong, TelcoAds gửi một đối tượng JSON về trang Publisher bằng `postMessage`. Cùng đối tượng này được trả trong phản hồi dạng 2 của `/ident` và ở `/ident/result`.

| Trường | Kiểu | Mô tả |
|---|---|---|
| `source` | string | Luôn là `telcoad-ident`. SDK dùng để lọc thông điệp. |
| `status` | string | `ok`: định danh thành công. `no_match`: không định danh được (Wi-Fi, ngoài mạng Viettel). `error`: lỗi xử lý, xem `error_code`. `pending`: chỉ có ở `/ident/result`. |
| `ident_token` | string | Chỉ có khi `status = ok`. Đây chính là `sid`, dùng cho API đối ứng segment. |
| `ttl` | integer | Chỉ có khi `status = ok`. Số giây `sid` còn hiệu lực tại thời điểm trả, tối đa bằng thời hạn cấu hình cho Publisher (mặc định 300). |
| `nonce` | string | Giá trị `nonce` SDK đã gửi ở `/ident`. |
| `error_code` | string | Chuỗi rỗng khi không có lỗi. |
| `error_message` | string | Chuỗi rỗng khi không có lỗi. |
| `request_id` | string | Mã truy vết của request, gửi kèm khi cần TelcoAds hỗ trợ tra soát. |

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

`no_match` không phải lỗi. Đó là kết quả hợp lệ khi người dùng không thuộc phạm vi định danh. Tiếp tục với quảng cáo không cá nhân hoá.

#### Bảng mã lỗi định danh

Máy chủ định danh trả lỗi dưới dạng JSON như ví dụ sau.

```json
{
  "error_code": "INVALID_INPUT",
  "error_message": "Dữ liệu đầu vào không hợp lệ",
  "request_id": "04622c5a1a2c427783c100e6e77ea65c"
}
```

Các mã HTTP dưới đây áp dụng cho `GET /ident` và `GET /ident/result`.

| HTTP | `error_code` | Nguyên nhân thường gặp | Xử lý |
|---|---|---|---|
| 400 | `INVALID_INPUT` | Thiếu hoặc rỗng `site_id`, `client_id`. `site_id` chứa ký tự `~`. `nonce` không phải 24 ký tự hex. Trang gọi không phải HTTPS (thiếu hoặc sai header Origin). | Sửa tích hợp, không gửi lại cùng dữ liệu. |
| 401 | `UNAUTHORIZED` | `client_id` không tồn tại, không hoạt động hoặc không có quyền Publisher. | Kiểm tra clientId và môi trường. Liên hệ TelcoAds nếu cần. |
| 400 | `STATE_INVALID` | Gọi `/ident/result` từ trang gốc khác hoặc `nonce` khác phiên đã mở. | Không gửi lại. |
| 400 | `STATE_EXPIRED` | `/ident/result`: phiên định danh quá hạn (mặc định 120 giây) hoặc kết quả đã được đọc. | Phiên cũ không còn kết quả để lấy. Không tự gọi lại. |
| 404 | `IDENT_DISABLED` | Luồng định danh chưa được bật ở môi trường đang gọi. | Liên hệ TelcoAds. |
| 503 | `KDD_UNAVAILABLE` | Publisher chưa được bật dịch vụ khử định danh nguồn VTNET. | Liên hệ TelcoAds. |
| 429 | `RATE_LIMIT_EXCEEDED` | Vượt quá số lượng request định danh cho phép. | SDK trả `null`. Lần gọi sau thử lại. |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống. | SDK trả `null`. Ghi nhận `request_id` và liên hệ Viettel khi lỗi kéo dài. |

Khi kết quả định danh có `status = error`, xem các mã sau.

| `error_code` | Nguyên nhân thường gặp |
|---|---|
| `VTNET_TIMEOUT`, `VTNET_AUTH_FAILED`, `VTNET_BAD_RESPONSE` | Lỗi phát sinh khi xác thực thuê bao (phản hồi chậm, bị từ chối, phản hồi không hợp lệ). Danh sách mã có thể thay đổi, không cần xử lý theo từng mã. |
| `DCR_UNAVAILABLE` | Hệ thống dữ liệu segment tạm gián đoạn. |
| `STATE_INVALID` | Phiên định danh không hợp lệ (khác mạng truy cập hoặc đối tác so với lúc mở phiên). |
| `INTERNAL_ERROR` | Lỗi hệ thống. |

Nếu không nhận được mã hợp lệ, SDK trả `null`. Khi cần hỗ trợ, gửi kèm `request_id` cho TelcoAds.

### Lấy kết quả dự phòng — GET /ident/result

SDK gọi API này song song với việc chờ `postMessage` để dự phòng khi thông điệp bị mất. Kết quả được giữ 60 giây, chỉ đọc được một lần và chỉ trả cho đúng trang gốc (Origin) cùng `nonce` đã mở phiên. SDK kiểm tra định kỳ mỗi 1,5 giây trong khi chờ kết quả xác thực.

#### Endpoint

```
GET {{TELCOADS_BASE_URL}}/ident/result?state_id={{state-id}}&nonce={{nonce}}&channel_type=website
```

#### Tham số query

| Trường | Kiểu | Bắt buộc | Điều kiện | Mô tả |
|---|---|---|---|---|
| `state_id` | string | Có | Đúng giá trị nhận từ `/ident` | Mã phiên định danh. |
| `nonce` | string | Có | Trùng `nonce` đã gửi ở `/ident` | Mã ngẫu nhiên của phiên. |
| `channel_type` | string | Không | `website` hoặc `app` | Kênh truy cập, trùng giá trị đã gửi ở `/ident`. SDK tự gửi. |

#### Phản hồi thành công — 200 OK

Phản hồi là đối tượng [Kết quả định danh](#kết-quả-định-danh), trong đó `status` có thêm giá trị `pending`: chưa có kết quả, hỏi lại sau. Phiên đã hết hạn hoặc kết quả đã được đọc trả HTTP 400 `STATE_EXPIRED`, không cần tự gọi lại.

```json
{
  "source": "telcoad-ident",
  "status": "pending",
  "error_code": "",
  "error_message": "",
  "request_id": "0a1b2c3d4e5f60718293a4b5c6d7e8f9"
}
```

Tra mã lỗi HTTP trong [Bảng mã lỗi](#bảng-mã-lỗi-định-danh) của API Định danh.
