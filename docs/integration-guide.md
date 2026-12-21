# Tích hợp TelcoAds trên website và backend DSP

Web SDK **v3.1.0** · Tài liệu 3.2 · 21/12/2026 · [English](integration-guide.en.md)

Web SDK **v3.1.0** lấy mã `sid` để website gửi cùng yêu cầu quảng cáo. Mỗi Publisher đăng ký một dịch vụ với Viettel. Dịch vụ này quyết định cách SDK lấy mã và API đối ứng của nền tảng mua quảng cáo (DSP).

Dịch vụ chính là **Khử định danh qua VAAA**. Khử định danh qua VTNET là dịch vụ tuỳ chọn, trình bày ở [mục riêng](#khử-định-danh-qua-vtnet-tuỳ-chọn).

| Vai trò | Công việc | Mục hướng dẫn |
|---|---|---|
| Website (Publisher) | Nhúng SDK, lấy `sid` và chuyển cho nền tảng quảng cáo | [Tích hợp website](#tích-hợp-website-với-web-sdk) |
| Máy chủ của nền tảng mua quảng cáo (DSP) | Dùng `sid` để kiểm tra người dùng thuộc nhóm đối tượng nào trong danh sách mục tiêu | [Tích hợp backend](#tích-hợp-backend-với-telcoads-api) |
| Hệ thống đang dùng v2.0.1 hoặc v3.0 | Kiểm tra cấu hình và API đối ứng | [Nâng cấp SDK](#nâng-cấp-từ-v30) |

Tra cứu nhanh · [Kiểm thử](#tự-kiểm-tra-sau-khi-tích-hợp) · [Chẩn đoán lỗi](#tìm-nguyên-nhân-khi-không-có-sid) · [Cấu hình SDK](#tra-cứu-cấu-hình-sdk) · [API định danh](#api-định-danh--post-identify)

## Tổng quan

| Dịch vụ đăng ký | Cấu hình SDK | SDK lấy `sid` | Backend DSP đối ứng |
|---|---|---|---|
| **Khử định danh qua VAAA** (dịch vụ chính) | `mode: 'kdd'`, `numberSource: 'vaaa'` | `POST /identify` | `POST /api/v1/matching/deidentified` |
| Định danh qua VAAA | `mode: 'vaaa'` | `POST /identify` | `POST /v1/match` |
| Khử định danh qua VTNET (tuỳ chọn) | `mode: 'kdd'`, `numberSource: 'vtnet'` | `GET /ident` | `POST /api/v1/matching/deidentified` |

Với VAAA, TelcoAds nhận diện thuê bao từ IP mạng di động của yêu cầu. SDK gọi [POST /identify](#api-định-danh--post-identify) một lần, không mở cổng xác thực.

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
        S->>T: POST /identify
        T-->>S: sid và ttl, hoặc lỗi
        S-->>W: sid hoặc null
    end
    W->>D: Yêu cầu quảng cáo, kèm sid nếu có
    D->>T: POST /api/v1/matching/deidentified
    T-->>D: matched_segment_ids
```

**Ví dụ với dịch vụ Khử định danh.** Một chiến dịch nhắm tới ba nhóm đối tượng (segment) là `SEG-1001`, `SEG-1002` và `SEG-1003`.

1. **Website** gọi `TelcoAds.getSid()`. Nếu nhận được một chuỗi `sid`, website đính kèm chuỗi đó vào yêu cầu quảng cáo gửi DSP.
2. **Backend DSP** gửi `sid` cùng ba mã nhóm mục tiêu cho TelcoAds.
3. **TelcoAds** trả về `["SEG-1003"]` nếu chỉ nhóm thứ ba khớp và đang hoạt động. DSP dùng kết quả này để chọn quảng cáo.

Hai dịch vụ Khử định danh trả mã chứa tập segment và thời hạn đã mã hoá. Định danh qua VAAA trả mã định danh. Website chuyển nguyên chuỗi `sid` cho DSP. Các API không trả số điện thoại.

**Không có `sid`**: website gửi yêu cầu quảng cáo không kèm `sid`. DSP bỏ qua bước đối ứng segment và phục vụ quảng cáo không cá nhân hoá. **Có `sid` nhưng danh sách khớp rỗng**: DSP đã đối ứng thành công và người dùng không thuộc nhóm mục tiêu nào. Hai trường hợp này không gọi lại cho cùng lượt quảng cáo.

## Tích hợp website với Web SDK

### 1. Đăng ký và nhận mã tích hợp

Gửi đầu mối TelcoAds danh sách domain sẽ nhúng SDK, gồm cả `www`, subdomain và môi trường thử nghiệm (staging). Viettel đăng ký domain, cấp `clientId`, `siteId` và gửi lại **mã tích hợp** cho đúng dịch vụ và môi trường. Mã tích hợp gồm thẻ tải SDK và lệnh `TelcoAds.init(...)`.

Trước khi nhúng mã, kiểm tra ba điểm sau.

- Trang chạy trên HTTPS. Môi trường phát triển dùng `http://localhost`. Không mở trực tiếp tệp HTML bằng `file://`.
- Trang dùng Content Security Policy (CSP) cần cho phép các máy chủ trong [bảng cấu hình CSP](#cấu-hình-csp).
- Thống nhất với DSP tên và vị trí trường chứa `sid` trong yêu cầu quảng cáo. TelcoAds không quy định trường này.

### 2. Nhúng SDK và khởi tạo một lần

Dán mã tích hợp trước đoạn mã gọi SDK, chẳng hạn ngay trước `</body>`. SDK là một tệp JavaScript, không cần cài thư viện hay biên dịch. Nếu đã dán mã tích hợp, **không dán thêm ví dụ bên dưới**.

Ví dụ dưới đây dùng **Khử định danh qua VAAA**. Thay cả đoạn bằng mã tích hợp Viettel gửi để dùng đúng dịch vụ và môi trường.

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

- `clientId` xác định Publisher. `siteId` phân biệt từng website của Publisher, ví dụ trang tin và trang thể thao. Không dùng ký tự `~` trong `siteId`.
- Giữ nguyên `mode`, `numberSource`, `partnerId` (mã Data Vendor) và `endpoint` theo mã tích hợp. Mã tích hợp của hai dịch vụ còn lại chỉ khác ở các trường này, xem [bảng dịch vụ](#tổng-quan).
- Khi tự lưu trữ SDK, dùng [đúng tệp phát hành](../dist/telcoads-live-sdk.min.js) và giữ nguyên `integrity` để trình duyệt kiểm tra nội dung tệp.

Thông tin xác thực của DSP chỉ dùng trên backend. Không đưa khoá bí mật hay chứng chỉ của DSP vào mã website.

### 3. Gắn sid vào yêu cầu quảng cáo

`getSid()` trả về một Promise, kết quả là chuỗi `sid` hoặc `null`. SDK không tự gửi yêu cầu quảng cáo cho DSP.

Ví dụ dưới đây giả sử DSP nhận trường `sid` ở cấp ngoài cùng. Website cho phép chờ tối đa **200 ms** trước khi gửi quảng cáo. Con số 200 ms chỉ để minh hoạ. Website đặt giới hạn theo hệ thống quảng cáo của mình.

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

Hết 200 ms, website dừng chờ. SDK tiếp tục chạy và lưu mã cho lượt sau. Không gửi lại quảng cáo khi mã về muộn. Gọi `getSid()` ngay khi trang có `<body>` để mã về kịp lượt quảng cáo đầu. Không chặn hiển thị trang trong lúc chờ.

### Tự kiểm tra sau khi tích hợp

Có thể dùng [trang HTML mẫu](../examples/basic-website/index.html) để kiểm tra riêng bước lấy mã. Thay cấu hình mẫu bằng mã tích hợp rồi mở trang qua HTTPS. Để kiểm tra cả bước gửi quảng cáo, mở **DevTools → Network** trên website đã tích hợp và xem nội dung yêu cầu gửi DSP.

TelcoAds nhận diện thuê bao di động Viettel đang dùng dữ liệu di động Viettel tại Việt Nam. Khi đổi mạng để thử, xoá mã đã lưu trên **trang thử nghiệm** rồi tải lại trang. Không xoá thì SDK trả mã cũ và không gọi mạng. Tải lại trang cũng xoá thời gian nghỉ sau lỗi 401 hoặc 404.

```js
localStorage.removeItem('telcoads:sid');
location.reload();
```

| Cách thử | Kết quả cần kiểm tra |
|---|---|
| Dùng 4G/5G Viettel tại Việt Nam, tắt Wi-Fi và xoá mã cũ | Network có đúng một yêu cầu `POST /identify`, trả HTTP 200 kèm `sid`. Nếu mã về kịp, yêu cầu quảng cáo có `sid`. |
| Gọi lại `getSid()` trên cùng trang khi mã còn trong bộ nhớ đệm | Nhận lại cùng mã, không có yêu cầu định danh mới. `inspect().source` là `cache`. |
| Xoá mã và thử qua Wi-Fi hoặc mạng khác | `POST /identify` trả HTTP 404 `IDENTIFY_FAILED`. `getSid()` trả `null`. Website gửi quảng cáo không kèm `sid`. |
| Gọi lại `getSid()` ngay sau lỗi 404 trên cùng trang | Không có yêu cầu mới trong thời gian nghỉ `negativeTtlS` (mặc định 60 giây). `getSid()` trả `null` ngay. |
| Giả lập mạng chậm hơn giới hạn chờ của website | Mỗi vị trí quảng cáo chỉ gửi một yêu cầu cho lượt này, kể cả khi mã về sau. |

### Tìm nguyên nhân khi không có sid

Sau khi `getSid()` hoàn tất, chạy đoạn sau trong Console để xem kết quả gần nhất mà không in mã người dùng.

```js
const { source, status, body, error } = TelcoAdsLive.inspect();
console.table({ source, httpStatus: status,
                error, requestId: body?.request_id });
```

| Dấu hiệu | Cách xử lý |
|---|---|
| `TelcoAds is not defined` | Kiểm tra thứ tự thẻ script, địa chỉ tải, `integrity` và lỗi CSP trong Console. |
| `init()` báo `TypeError` | Đối chiếu [tham số khởi tạo](#tham-số-init) với mã tích hợp. Cấu hình lấy từ nguồn động thì bọc `init()` trong `try/catch` để lỗi cấu hình không làm dừng mã quảng cáo. |
| `source` là `cache` | SDK dùng lại mã đã lưu. Các trường HTTP là kết quả của lần gọi trước. |
| `error` là `ORIGIN_KHONG_HOP_LE` | Trang chưa chạy HTTPS. Môi trường phát triển dùng `http://localhost`. |
| HTTP 401, `UNAUTHORIZED` | Kiểm tra `clientId` của Publisher, môi trường và trạng thái kích hoạt dịch vụ. |
| HTTP 404, `IDENTIFY_FAILED` | Không nhận diện được thuê bao, thường do Wi-Fi hoặc mạng khác. Gửi quảng cáo không kèm mã. |
| `source` là `nghỉ sau không match` | SDK đang trong thời gian nghỉ sau HTTP 401 hoặc 404. Xem `status` và `error` của lần gọi trước, hoặc tải lại trang để thử lại. |
| HTTP 503 | Nguồn VAAA hoặc dịch vụ khử định danh tạm gián đoạn. SDK thử lại ở lần gọi sau. |
| Lỗi mạng, quá thời gian hoặc lỗi khác | Tra [bảng mã lỗi](#bảng-mã-lỗi-post-identify). Không tự tạo vòng lặp gọi `getSid()`. |

Với Khử định danh qua VTNET, xem thêm [chẩn đoán riêng của VTNET](#chẩn-đoán-riêng-của-vtnet).

Khi cần hỗ trợ, gửi đầu mối TelcoAds mã `request_id` của yêu cầu gặp lỗi. Mã này nằm trong phản hồi ở tab Network hoặc trong `body.request_id`. Không gửi toàn bộ kết quả `inspect()` vì kết quả này chứa `sid` và cấu hình tích hợp.

## Tích hợp backend với TelcoAds API

Hai dịch vụ Khử định danh, qua VAAA hay qua VTNET, dùng chung `POST /api/v1/matching/deidentified`. Các bước dưới đây áp dụng cho cả hai.

**Định danh qua VAAA** dùng `POST /v1/match` theo tài liệu API `/v1/match` do Viettel cung cấp. DSP đang dùng API này giữ nguyên cấu hình hiện tại.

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

Backend DSP gọi API đối ứng segment qua mTLS khi yêu cầu quảng cáo có `sid` và chiến dịch có nhóm mục tiêu. Thiếu một trong hai thì bỏ qua bước này. Thay các giá trị trong `{{...}}` bằng giá trị thực khi gửi.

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

Khi thành công, TelcoAds trả HTTP 200 và `success: true`. Đọc mảng **`data.matched_segment_ids`**. Mỗi mã trong mảng phải đồng thời có trong `sid`, nằm trong danh sách DSP gửi và đang hoạt động.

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

| Kết quả | Cách DSP xử lý kết quả |
|---|---|
| `success: true`, có mã khớp | DSP xét các nhóm khớp theo điều kiện chiến dịch. |
| `success: true`, mảng rỗng `[]` | Không có nhóm mục tiêu nào khớp. DSP tiếp tục chọn quảng cáo mà không dùng các nhóm này. |
| `success: false` | Phản hồi không có `data`. DSP xử lý theo `error_code` trong bảng dưới, không dựa vào nội dung `error_message`. |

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

## Nâng cấp từ v3.0

Mã tích hợp v3.0 dùng `mode: 'kdd'` và thiếu `numberSource` vẫn chạy qua VTNET. Để chuyển sang Khử định danh qua VAAA, đề nghị đầu mối TelcoAds gửi mã tích hợp mới, có `numberSource: 'vaaa'`, và thay toàn bộ mã cũ. DSP giữ nguyên `POST /api/v1/matching/deidentified`. Khi tự lưu trữ, cập nhật cả [tệp và giá trị integrity](../README.md#tệp-phát-hành).

## Nâng cấp từ Web SDK v2.0.1

1. **Website** nhận mã tích hợp mới từ đầu mối TelcoAds. Gỡ cả `telcoads-sdk-v2.min.js` và `init()` cũ trước khi nhúng `telcoads-live-sdk.min.js`. Hai phiên bản dùng chung biến toàn cục `TelcoAds`.
2. Giữ `TelcoAds.getSid()`. Dùng `endpoint` thay `identUrl`, bỏ `debug` và `authTimeoutMs`. VAAA dùng `negativeTtlS` như v2.
3. **DSP** chuyển sang [API DCR qua mTLS](#tích-hợp-backend-với-telcoads-api) cho dịch vụ Khử định danh và nhận danh mục segment qua kênh DCR. Định danh qua VAAA giữ `POST /v1/match`.
4. Kiểm tra CSP và [thử lại trên website](#tự-kiểm-tra-sau-khi-tích-hợp). Xác nhận DSP nhận được mã mới và đọc được cả trường hợp có nhóm khớp lẫn mảng rỗng.

## Tra cứu cấu hình SDK

### Tham số `init()`

| Tham số | Bắt buộc | Mặc định | Mô tả |
|---|---|---|---|
| `siteId` | Có | — | Mã website. Không chứa ký tự `~`. |
| `clientId` | Có | — | Mã Publisher do TelcoAds cấp. Sai hoặc chưa kích hoạt sẽ nhận `401`. |
| `endpoint` | Có | — | URL HTTPS kết thúc bằng `/ident` hoặc `/identify`. SDK tự chọn đường dẫn theo dịch vụ trên cùng máy chủ. |
| `mode`, `numberSource`, `partnerId` | Theo mã tích hợp | — | Giữ nguyên [cấu hình theo dịch vụ](#tổng-quan). |
| `channelType` | Không | `website` | `website` hoặc `app`. |
| `timeoutMs` | Không | `15000` | Giới hạn chờ yêu cầu định danh, tính bằng ms. |
| `negativeTtlS` | Không | `60` | Chỉ VAAA. Số giây tạm ngừng gửi yêu cầu sau HTTP 401 hoặc 404. |
| `apiKey` | Không | — | Khoá gói dịch vụ API Gateway do Viettel cấp (nếu có). Giá trị công khai, không phải mật khẩu. |
| `vtnetTimeoutMs`, `popup`, `onAuthUrl` | Không | — | Chỉ dùng với VTNET, xem [cấu hình riêng của VTNET](#cấu-hình-riêng-của-vtnet). |

### Cấu hình CSP

Nếu website có CSP, thêm các máy chủ do Viettel cung cấp cho đúng môi trường vào các chỉ thị tương ứng.

| Chỉ thị | Máy chủ cần cho phép |
|---|---|
| `script-src` | Nơi tải tệp SDK |
| `connect-src` | Máy chủ định danh TelcoAds |

Khử định danh qua VTNET cần thêm `frame-src`, xem [cấu hình riêng của VTNET](#cấu-hình-riêng-của-vtnet).

### Hành vi SDK

- SDK lưu mã trong bộ nhớ của trang và trong `localStorage` với khoá `telcoads:sid`. Khi trình duyệt chặn lưu trữ, SDK dùng bộ nhớ của trang.
- Viettel cấu hình thời hạn mã theo Publisher, từ 60 đến 86.400 giây, mặc định 300 giây. SDK dựa vào `ttl` hoặc `expire_time` và ngừng dùng mã trong bộ nhớ đệm trước hạn 5 giây. Lần gọi sau sẽ yêu cầu mã khi cần.
- SDK kiểm tra website, Publisher, địa chỉ định danh, kênh, nguồn (VAAA hoặc VTNET) và khoá API trước khi dùng lại mã đã lưu. Nhiều vị trí quảng cáo gọi đồng thời trên cùng trang sẽ dùng chung một lần định danh.
- Với VAAA, sau HTTP 401 hoặc 404, SDK trả `null` ngay trong thời gian nghỉ `negativeTtlS`. Thời gian nghỉ chỉ giữ trong trang, tải lại trang sẽ thử lại. Lỗi 503 và lỗi mạng không tạo thời gian nghỉ.

## API định danh — POST /identify

SDK tự gọi API này cho hai dịch vụ qua VAAA. Nội dung dưới đây giúp đối tác kiểm tra khi tích hợp và đối soát khi có sự cố.

TelcoAds nhận diện thuê bao từ IP mạng di động của yêu cầu. Website không gửi trường IP.

### Endpoint

```
POST {{TELCOADS_BASE_URL}}/identify
```

`{{TELCOADS_BASE_URL}}` là máy chủ định danh trong tham số `endpoint` của mã tích hợp, bỏ phần `/identify` hoặc `/ident` ở cuối. Ví dụ `endpoint` là `https://{{api-host}}/identify` thì `{{TELCOADS_BASE_URL}}` là `https://{{api-host}}`.

### Header

| Tên | Bắt buộc | Mô tả |
|---|---|---|
| `Content-Type` | Có | `application/json`. SDK tự gắn. |
| `X-Gravitee-Api-Key` | Khi Viettel cấp | Khoá gói dịch vụ API Gateway. SDK gửi khi có tham số `apiKey`. |

### Body

| Trường | Kiểu | Bắt buộc | Điều kiện | Mô tả |
|---|---|---|---|---|
| `site_id` | string | Có | Không rỗng. Không chứa ký tự `~` | Mã website Publisher, lấy từ `siteId`. |
| `client_id` | string | Có | Publisher đang hoạt động và đã bật dịch vụ qua VAAA | Mã Publisher, lấy từ `clientId`. |
| `channel_type` | string | Có | `website` hoặc `app` | Kênh truy cập, lấy từ `channelType` (mặc định `website`). |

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

### Phản hồi thành công — 200 OK

| Trường | Kiểu | Mô tả |
|---|---|---|
| `sid` | string | Mã gửi cùng yêu cầu quảng cáo. Với Khử định danh, mã chứa tập segment và thời hạn đã mã hoá. |
| `ttl` | integer | Khử định danh qua VAAA. Số giây mã còn hiệu lực, tối đa bằng thời hạn cấu hình cho Publisher (mặc định 300). |
| `expire_time` | integer | Định danh qua VAAA. Thời điểm hết hạn, tính bằng giây Unix. |
| `puid`, `eid` | — | Website không cần đọc. SDK chỉ dùng `sid` và thời hạn. |
| `error_code`, `error_message` | string | Chuỗi rỗng khi thành công. |
| `request_id` | string | Mã truy vết của yêu cầu, gửi kèm khi cần TelcoAds hỗ trợ tra soát. |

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

### Bảng mã lỗi POST /identify

Máy chủ định danh trả lỗi dạng JSON như ví dụ sau. Khi có lỗi, SDK trả `null` và website gửi yêu cầu quảng cáo không kèm `sid`.

```json
{
  "error_code": "INVALID_INPUT",
  "error_message": "Dữ liệu đầu vào không hợp lệ",
  "request_id": "04622c5a1a2c427783c100e6e77ea65c"
}
```

| HTTP | `error_code` | Nguyên nhân thường gặp | SDK xử lý |
|---|---|---|---|
| 400 | `INVALID_INPUT` | JSON sai, thiếu trường bắt buộc hoặc `site_id` chứa ký tự `~`. | Trả `null`. Sửa tích hợp, không gửi lại cùng dữ liệu. |
| 401 | `UNAUTHORIZED` | `client_id` không tồn tại, không hoạt động hoặc chưa có quyền dùng VAAA. | Trả `null` và nghỉ `negativeTtlS` giây. Kiểm tra `clientId` và môi trường. |
| 404 | `IDENTIFY_FAILED` | Không nhận diện được thuê bao, thường do Wi-Fi hoặc mạng khác. | Trả `null` và nghỉ `negativeTtlS` giây. |
| 503 | `SIGNAL_TIMEOUT`, `OVER_TPS` | Nguồn VAAA phản hồi chậm hoặc vượt giới hạn tần suất. | Trả `null`. Thử lại ở lần gọi sau. |
| 503 | `KDD_UNAVAILABLE`, `DCR_UNAVAILABLE` | Dịch vụ khử định danh hoặc dữ liệu nhóm tạm gián đoạn. | Trả `null`. Thử lại ở lần gọi sau. |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống. | Trả `null`. Nếu lỗi kéo dài, gửi `request_id` cho TelcoAds. |

Chỉ HTTP 401 và 404 kích hoạt thời gian nghỉ `negativeTtlS`. Trong thời gian này, `getSid()` trả `null` ngay và không gửi yêu cầu mới. Không gọi lặp để chờ mã.

## Khử định danh qua VTNET (tuỳ chọn)

Viettel bật dịch vụ tuỳ chọn này theo đăng ký của từng Publisher. Phía DSP dùng cùng `POST /api/v1/matching/deidentified` như Khử định danh qua VAAA. Phía website có các khác biệt dưới đây.

### Cấu hình riêng của VTNET

Mã tích hợp dùng `mode: 'kdd'` và `numberSource: 'vtnet'`. Mã tích hợp v3.0 thiếu `numberSource` cũng chạy qua VTNET.

| Hạng mục | Khác biệt so với VAAA |
|---|---|
| Cách lấy mã | SDK gọi `GET /ident`. Nếu chưa có mã, SDK mở cổng xác thực nhà mạng trong iframe ẩn rồi nhận kết quả qua `postMessage`, song song hỏi `GET /ident/result`. |
| `vtnetTimeoutMs` | Mặc định `120000`. Giới hạn chờ xác thực qua cổng nhà mạng, tính bằng ms. Phiên xác thực mặc định kéo dài 120 giây, tăng thời gian chờ không kéo dài phiên. |
| `popup`, `onAuthUrl` | `popup` mặc định `false`: mở cổng trong iframe ẩn, không cần thao tác của người dùng. Với `true`, gọi `getSid()` khi người dùng bấm. `onAuthUrl` nhận URL cổng xác thực khi trình duyệt chặn cửa sổ bật lên. |
| CSP | Thêm `frame-src` cho cổng xác thực nhà mạng và máy chủ định danh TelcoAds. |
| Thời gian chờ | Khi chưa có mã, thời gian chờ gồm `timeoutMs` cho yêu cầu ban đầu và `vtnetTimeoutMs` cho bước xác thực. |
| Lỗi không nhận diện được | Trả `status: no_match`, không có thời gian nghỉ. |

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

### Chẩn đoán riêng của VTNET

| Dấu hiệu | Cách xử lý |
|---|---|
| Network có `GET /ident` thay vì `POST /identify` | Mã tích hợp đang cấu hình VTNET. Nếu Publisher đăng ký VAAA, đề nghị đầu mối TelcoAds gửi lại mã tích hợp. |
| HTTP 200 nhưng chưa có mã | Nếu có `authorize_url`, SDK còn chờ xác thực. Kiểm tra iframe, `frame-src` và `/ident/result` trong Network. |
| `status` là `no_match` | Không nhận diện được thuê bao. Gửi quảng cáo không kèm mã. |
| HTTP 503, `KDD_UNAVAILABLE` | Publisher chưa được bật dịch vụ khử định danh nguồn VTNET. Liên hệ TelcoAds. |

### API Định danh — GET /ident

Khi không dùng được mã trong bộ nhớ đệm, SDK gọi API này. Máy chủ trả mã ngay khi đã có mã còn hạn cho cùng Publisher và mạng truy cập.

#### Endpoint

```
GET {{TELCOADS_BASE_URL}}/ident?site_id={{site-id}}&client_id={{publisher-client-id}}&nonce={{nonce}}&channel_type=website
```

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

#### Phản hồi thành công — 200 OK

Kiểm tra trường `status` để phân biệt hai dạng phản hồi.

**Dạng 1 — Không có `status`.** SDK cần mở cổng xác thực.

| Trường | Kiểu | Mô tả |
|---|---|---|
| `authorize_url` | string | Địa chỉ cổng xác thực để SDK mở trong iframe ẩn. Chỉ dùng một lần và phải mở ngay. |
| `state_id` | string | Mã phiên định danh, dùng cho `GET /ident/result`. |
| `expire_in` | integer | Số giây phiên định danh còn hiệu lực, mặc định 120. |
| `error_code`, `error_message` | string | Chuỗi rỗng khi thành công. |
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

**Dạng 2 — Có `status`.** Kết quả `ok` (đã có `sid` còn hạn) hoặc `no_match` được trả ngay. Cấu trúc giống mục [Kết quả định danh VTNET](#kết-quả-định-danh-vtnet), không cần qua cổng xác thực.

#### Kết quả định danh VTNET

SDK chỉ nhận thông điệp từ đúng máy chủ TelcoAds, có đúng `source` và `nonce` của phiên. Sau khi cổng xác thực xử lý xong, TelcoAds gửi một đối tượng JSON về trang Publisher bằng `postMessage`. Cùng đối tượng này được trả trong phản hồi dạng 2 của `/ident` và ở `/ident/result`.

| Trường | Kiểu | Mô tả |
|---|---|---|
| `source` | string | Luôn là `telcoad-ident`. SDK dùng để lọc thông điệp. |
| `status` | string | `ok`: định danh thành công. `no_match`: không định danh được (Wi-Fi, ngoài mạng Viettel). `error`: lỗi xử lý, xem `error_code`. `pending`: chỉ có ở `/ident/result`. |
| `ident_token` | string | Chỉ có khi `status = ok`. Đây chính là `sid`, dùng cho API đối ứng segment. |
| `ttl` | integer | Chỉ có khi `status = ok`. Số giây `sid` còn hiệu lực tại thời điểm trả, tối đa bằng thời hạn cấu hình cho Publisher (mặc định 300). |
| `nonce` | string | Giá trị `nonce` SDK đã gửi ở `/ident`. |
| `error_code`, `error_message` | string | Chuỗi rỗng khi không có lỗi. |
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

#### Bảng mã lỗi GET /ident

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
| `VTNET_TIMEOUT`, `VTNET_AUTH_FAILED`, `VTNET_BAD_RESPONSE` | Lỗi phát sinh khi xác thực thuê bao (phản hồi chậm, bị từ chối, phản hồi không hợp lệ). SDK xử lý chung các mã này, website không xử lý riêng từng mã. |
| `DCR_UNAVAILABLE` | Hệ thống dữ liệu segment tạm gián đoạn. |
| `STATE_INVALID` | Phiên định danh không hợp lệ (khác mạng truy cập hoặc đối tác so với lúc mở phiên). |
| `INTERNAL_ERROR` | Lỗi hệ thống. |

Nếu không nhận được mã hợp lệ, SDK trả `null`. Khi cần hỗ trợ, gửi kèm `request_id` cho TelcoAds.

### Lấy kết quả dự phòng — GET /ident/result

SDK gọi API này song song với việc chờ `postMessage` để dự phòng khi thông điệp bị mất. Kết quả được giữ 60 giây, chỉ đọc được một lần và chỉ trả cho đúng trang gốc (Origin) cùng `nonce` đã mở phiên. SDK kiểm tra định kỳ mỗi 1,5 giây trong khi chờ kết quả xác thực.

```
GET {{TELCOADS_BASE_URL}}/ident/result?state_id={{state-id}}&nonce={{nonce}}&channel_type=website
```

| Trường | Kiểu | Bắt buộc | Điều kiện | Mô tả |
|---|---|---|---|---|
| `state_id` | string | Có | Đúng giá trị nhận từ `/ident` | Mã phiên định danh. |
| `nonce` | string | Có | Trùng `nonce` đã gửi ở `/ident` | Mã ngẫu nhiên của phiên. |
| `channel_type` | string | Không | `website` hoặc `app` | Kênh truy cập, trùng giá trị đã gửi ở `/ident`. SDK tự gửi. |

Phản hồi là đối tượng [Kết quả định danh VTNET](#kết-quả-định-danh-vtnet), trong đó `status` có thêm giá trị `pending`: chưa có kết quả, hỏi lại sau. Phiên đã hết hạn hoặc kết quả đã được đọc trả HTTP 400 `STATE_EXPIRED`, không cần tự gọi lại. Tra mã lỗi HTTP trong [bảng mã lỗi GET /ident](#bảng-mã-lỗi-get-ident).
