# TelcoAds — Tài liệu hướng dẫn tích hợp

**Phiên bản:** 3.1 (Web SDK v3.0.0, luồng khử định danh qua nguồn VTNET) · **Cập nhật:** 21/12/2026 · [English](integration-guide.en.md)

Tài liệu này hướng dẫn đối tác tích hợp giải pháp TelcoAds vào hệ thống quảng cáo, gồm tích hợp Web SDK trên website và kết nối API từ backend.

Từ phiên bản 3.0, thuê bao được nhận diện qua cổng xác thực của nhà mạng. TelcoAds cấp `sid` là mã khử định danh đã mã hoá sẵn tập segment của người dùng và thời hạn. Mã gọi SDK phía Publisher vẫn là `TelcoAds.init()` rồi `TelcoAds.getSid()`, nhưng cấu hình `init()` lấy nguyên từ mã tích hợp trên TelcoAds Portal. Đối tác đang dùng Web SDK v2.0.1 xem mục [Nâng cấp từ Web SDK v2.0.1](#nâng-cấp-từ-web-sdk-v201).

## Mục lục

- [Tổng quan](#tổng-quan)
  - [Luồng nhắm quảng cáo](#luồng-nhắm-quảng-cáo)
  - [Phân biệt các vai trò](#phân-biệt-các-vai-trò)
- [Tích hợp Website với Web SDK](#tích-hợp-website-với-web-sdk)
  - [Cài đặt SDK](#cài-đặt-sdk)
  - [Nhúng và khởi tạo](#nhúng-và-khởi-tạo)
  - [Tham số `init()`](#tham-số-init)
  - [Hành vi SDK](#hành-vi-sdk)
  - [Lưu ý khi tích hợp](#lưu-ý-khi-tích-hợp)
  - [Nâng cấp từ Web SDK v2.0.1](#nâng-cấp-từ-web-sdk-v201)
  - [Tự kiểm tra sau khi tích hợp](#tự-kiểm-tra-sau-khi-tích-hợp)
- [Tích hợp Backend với TelcoAds API](#tích-hợp-backend-với-telcoads-api)
  - [Quy ước chung](#quy-ước-chung)
  - [Danh sách endpoint](#danh-sách-endpoint)
- [Đặc tả API](#đặc-tả-api)
  - [API Định danh — GET /ident](#api-định-danh--get-ident)
  - [Lấy kết quả dự phòng — GET /ident/result](#lấy-kết-quả-dự-phòng--get-identresult)
  - [API Đối ứng segment — POST /api/v1/matching/deidentified](#api-đối-ứng-segment--post-apiv1matchingdeidentified)
- [Xử lý lỗi và retry](#xử-lý-lỗi-và-retry)

## Tổng quan

### Luồng nhắm quảng cáo

TelcoAds cung cấp 2 API cho luồng nhắm quảng cáo:

- **API Định danh — `GET /ident`** (gọi qua SDK): cấp mã khử định danh (`sid`) cho phiên truy cập của người dùng.
- **API Đối ứng segment — `POST /api/v1/matching/deidentified`** (gọi từ backend của DSP): đối ứng segment chứa trong `sid` với danh sách segment mà DSP quan tâm.

`GET /ident/result` là API dự phòng do SDK tự gọi, đối tác không cần gọi trực tiếp.

```mermaid
sequenceDiagram
    participant B as Trình duyệt (SDK)
    participant T as TelcoAds
    participant G as Cổng xác thực nhà mạng
    participant D as DSP (server)
    B->>T: GET /ident
    alt Đã có sid còn hạn
        T-->>B: status = ok, ident_token (sid), ttl
    else Chưa có sid
        T-->>B: authorize_url, state_id
        B->>G: mở authorize_url trong iframe ẩn
        G->>T: nhận diện thuê bao, chuyển về TelcoAds
        T-->>B: kết quả qua postMessage (dự phòng: GET /ident/result)
    end
    B->>D: ad request kèm sid
    D->>T: POST /api/v1/matching/deidentified
    T-->>D: matched_segment_ids
```

Các bước:

1. SDK gọi `GET /ident`. Nếu đã có `sid` còn hạn cho cùng Publisher và cùng mạng truy cập, TelcoAds trả `sid` ngay.
2. Nếu chưa có, TelcoAds trả địa chỉ cổng xác thực của nhà mạng. SDK mở cổng trong iframe ẩn. Cổng nhận diện thuê bao qua mạng di động rồi chuyển về TelcoAds.
3. TelcoAds cấp `sid` và gửi kết quả về trang Publisher qua `postMessage`. Song song đó, SDK hỏi kết quả qua `GET /ident/result`.
4. Publisher gắn `sid` vào ad request gửi DSP. DSP gọi API đối ứng segment từ backend.

Các API không trả số thuê bao hay thông tin nhận dạng trực tiếp của người dùng. `sid` được mã hoá, chỉ TelcoAds đọc được. Publisher và DSP không giải mã được nội dung `sid`.

**Phạm vi định danh:** TelcoAds chỉ nhận diện được thuê bao di động Viettel đang dùng mạng dữ liệu di động Viettel tại Việt Nam. Người dùng qua Wi-Fi, mạng di động khác hoặc truy cập từ ngoài Việt Nam nhận kết quả `no_match`, khi đó `getSid()` trả `null`. Đây là kết quả bình thường. Khi kiểm thử từ nước ngoài, mọi lượt gọi đều trả `null`.

### Phân biệt các vai trò

| Khái niệm | Định nghĩa | Vai trò trong TelcoAds | Ví dụ |
|---|---|---|---|
| **Publisher** | Đơn vị sở hữu điểm tiếp xúc với người dùng. | Nhúng Web SDK. SDK gọi `GET /ident` khi người dùng truy cập website để nhận `sid`. Mỗi Publisher có `client_id` và thời hạn `sid` riêng. | Trang tin, website nội dung tích hợp SDK. |
| **DSP** | Nền tảng phục vụ bên mua quảng cáo. | Gọi API đối ứng segment từ backend với `sid` nhận trong ad request. DSP dùng chứng chỉ và credential riêng. | Hệ thống mua quảng cáo tự động của đối tác. |
| **Data Vendor** | Đơn vị cung cấp dữ liệu segment. | Cung cấp tập segment được mã hoá vào `sid`. Viettel gán Data Vendor cho Publisher trên Portal. | Đối tác dữ liệu của Viettel. |
| **Site** | Một website cụ thể thuộc Publisher. | Được nhận diện bằng `site_id` trong request định danh. | Publisher A có `news.example` và `sport.example` là hai Site khác nhau. |

## Tích hợp Website với Web SDK

Web SDK chạy trên website của Publisher để lấy `sid` khi người dùng truy cập và chuyển `sid` cùng ad request sang hệ thống Adtech/DSP.

SDK là 1 file vanilla JS (khoảng 5,8 KB), không dependency, không cần build. SDK gọi `GET /ident`, khi cần thì mở cổng xác thực trong iframe ẩn, rồi trả `sid` cho trang. API đối ứng segment là luồng server-to-server của DSP, SDK không gọi.

### Cài đặt SDK

SDK phát hành dưới tên tệp `telcoads-live-sdk.min.js`. Địa chỉ tải tệp và giá trị `integrity` nằm sẵn trong mã tích hợp Viettel cấp cho từng Publisher trên TelcoAds Portal (**Quản lý đối tác → Cấu hình dịch vụ → Cấp SDK**). Đối tác không cần và không nên tự cấu hình Base URL hoặc môi trường.

Giữ thuộc tính `integrity` để trình duyệt từ chối chạy nếu nội dung file bị thay đổi. Nếu muốn tự host, dùng đúng tệp Viettel cung cấp và giữ nguyên giá trị `integrity`.

Không tự thay đổi endpoint. Không nhúng credential của DSP vào SDK hay trình duyệt. API đối ứng segment phải gọi từ backend.

### Nhúng và khởi tạo

Dán nguyên mã tích hợp lấy từ Portal vào trang. Ví dụ (giá trị thật lấy từ Portal):

```html
<script src="https://{{cdn-host}}/telcoads-live-sdk.min.js"
        integrity="sha384-{{mã SRI do Portal cấp}}"
        crossorigin="anonymous"></script>
<script>
  TelcoAds.init({
    mode: 'kdd',                       // luồng dịch vụ đã cấu hình trên Portal, giữ nguyên
    partnerId: '{{data-vendor-id}}',   // Data Vendor, giữ nguyên
    siteId: '{{site-id}}',             // mã website, đổi được, không chứa ký tự ~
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

- `getSid()` không bao giờ throw hay reject. Mọi lỗi đều trả về `null` để luồng quảng cáo của Publisher không bị gián đoạn.
- `init()` throw `TypeError` ngay khi cấu hình sai: thiếu `siteId`, `clientId` hoặc `endpoint`; `endpoint` không phải https hoặc không kết thúc bằng `/ident` hay `/identify`; `siteId` chứa ký tự `~`. Nếu cấu hình lấy từ nguồn động (biến môi trường, CMS…), nên bọc `init()` trong `try/catch`.
- `sid` được gắn vào ad request theo đặc tả của hệ thống Adtech/DSP bạn dùng (tên trường do Adtech quy định). TelcoAds không quy định vị trí này.

### Tham số `init()`

| Tham số | Bắt buộc | Mặc định | Mô tả |
|---|---|---|---|
| `siteId` | Có | — | Mã website. Không chứa ký tự `~`. |
| `clientId` | Có | — | Mã Publisher do TelcoAds cấp. Sai hoặc chưa kích hoạt sẽ nhận `401`. |
| `endpoint` | Có | — | URL máy chủ định danh, https, kết thúc bằng `/ident` hoặc `/identify` (theo mã nhúng Portal). SDK luôn gọi `GET /ident` trên máy chủ này. Đuôi `/identify` trong mã Portal không phải API `POST /identify` của SDK v1 đã ngừng. |
| `mode`, `partnerId` | Theo mã Portal | — | Giữ nguyên như mã tích hợp. |
| `channelType` | Không | `website` | `website` hoặc `app`. |
| `timeoutMs` | Không | `15000` | Thời gian chờ tối đa của request `/ident`. Quá thời gian SDK trả `null`. |
| `vtnetTimeoutMs` | Không | `120000` | Thời gian chờ tối đa kết quả xác thực qua cổng nhà mạng. Xem lưu ý về thời gian chờ ở [Lưu ý khi tích hợp](#lưu-ý-khi-tích-hợp). |
| `popup` | Không | `false` | `false`: mở cổng xác thực trong iframe ẩn, không cần thao tác của người dùng. `true`: mở trong cửa sổ bật lên, khi đó phải gọi `getSid()` trong thao tác bấm. |
| `onAuthUrl` | Không | — | Chỉ dùng khi `popup: true`. Hàm nhận URL cổng xác thực khi trình duyệt chặn cửa sổ bật lên, để trang tự hiện liên kết cho người dùng bấm. |
| `apiKey` | Không | — | Khoá gói dịch vụ API Gateway do Viettel cấp (nếu có). Giá trị công khai, không phải mật khẩu. |

### Hành vi SDK

- `sid` và thời hạn được lưu ở localStorage khoá `telcoads:sid`. Thời hạn tính theo `ttl` máy chủ trả (số giây `sid` còn hiệu lực). SDK tự trừ hao 5 giây trước hạn và tự định danh lại khi hết hạn, hoặc khi bản ghi thuộc site, Publisher hay cấu hình khác.
- Nhiều ad slot cùng gọi `getSid()` chỉ sinh 1 phiên định danh (single-flight).
- Khi đã có sẵn kết quả, `/ident` trả `sid` ngay mà không cần qua cổng xác thực.
- Trường hợp còn lại, SDK mở cổng xác thực trong iframe ẩn (hoặc cửa sổ bật lên khi `popup: true`) và nhận kết quả qua `postMessage`. SDK chỉ chấp nhận thông điệp từ đúng máy chủ TelcoAds và đúng mã phiên. Song song đó, SDK hỏi kết quả qua `/ident/result` mỗi 1,5 giây, phòng khi thông điệp bị chặn hoặc bị mất.
- Không định danh được (`no_match`: Wi-Fi, ngoài mạng Viettel), sai `clientId` (401) hoặc lỗi tạm (429, 5xx, timeout, lỗi mạng): trả `null`, không ghi vào localStorage. Lần gọi `getSid()` sau sẽ thử lại.
- Nguyên nhân lần gọi gần nhất xem bằng `TelcoAdsLive.inspect()` (các trường `source`, `status`, `error`).
- Trình duyệt chặn localStorage (chế độ riêng tư, hết quota): SDK tự chuyển sang bộ nhớ tạm trong phiên trang.
- SDK chỉ đi luồng VTNET, không gọi `POST /identify`.

### Lưu ý khi tích hợp

- Trang nhúng SDK phải chạy HTTPS. TelcoAds từ chối (400) request định danh từ trang `http://`, trừ `http://localhost` để phát triển.
- Lần đầu chưa có `sid`, SDK tự mở cổng xác thực trong iframe ẩn: không cần thao tác bấm, có thể gọi `getSid()` ngay khi tải trang. Chỉ khi dùng `popup: true` mới phải gọi trong thao tác bấm (click/tap), và nên truyền `onAuthUrl` để tự hiện liên kết khi cửa sổ bị chặn.
- Thời gian chờ: trường hợp chậm nhất, `getSid()` trả kết quả sau khoảng `timeoutMs` cộng thời gian xác thực qua cổng nhà mạng (tối đa `vtnetTimeoutMs`). Khi `sid` còn hạn, `getSid()` trả ngay. Không chặn hiển thị trang để chờ `getSid()`.
- Phiên định danh hết hạn sau 120 giây (`expire_in`) và kết quả chỉ được giữ 60 giây. Đặt `vtnetTimeoutMs` lớn hơn 120000 không giúp lấy thêm kết quả. Có thể đặt thấp hơn mặc định cho vừa ngân sách thời gian của luồng quảng cáo.
- Nếu website dùng Content-Security-Policy, bổ sung `script-src` tới máy chủ CDN của SDK và `connect-src` tới máy chủ định danh TelcoAds. Cổng xác thực mở trong iframe ẩn nên cần thêm `frame-src` tới máy chủ cổng xác thực nhà mạng (Viettel cung cấp theo môi trường) và máy chủ định danh TelcoAds.
- Gỡ Web SDK v2.0.1 (`telcoads-sdk-v2.min.js`) khỏi trang trước khi nhúng bản này. Hai bản dùng chung biến toàn cục `TelcoAds`.
- Không nhúng credential DSP vào trang web. API đối ứng segment luôn gọi từ backend.
- Thời hạn `sid` do Viettel cấu hình cho từng Publisher (60 đến 86.400 giây, mặc định 300 giây). Hết hạn thì không dùng được để đối ứng segment.
- Coi `sid = null` là trạng thái bình thường (người dùng dùng Wi-Fi, ngoài mạng Viettel…): vẫn gửi ad request, chỉ là không có dữ liệu segment.

### Nâng cấp từ Web SDK v2.0.1

| Hạng mục | v2.0.1 | v3.0 (khử định danh) |
|---|---|---|
| File | `dist/telcoads-sdk-v2.min.js` (jsDelivr) | `telcoads-live-sdk.min.js`, địa chỉ và `integrity` trong mã tích hợp Portal |
| Loại `sid` | Mã định danh phiên, tra segment ở máy chủ | Mã khử định danh chứa sẵn tập segment và thời hạn |
| Cổng xác thực | iframe ẩn | iframe ẩn (mặc định); `popup: true` để mở cửa sổ bật lên |
| Tham số `init()` | `siteId`, `clientId`, `identUrl`, `timeoutMs`, `authTimeoutMs`, `negativeTtlS`, `debug` | `mode`, `partnerId`, `siteId`, `clientId`, `endpoint` (theo Portal); tuỳ chọn `timeoutMs`, `vtnetTimeoutMs`, `popup`, `onAuthUrl`, `apiKey`, `channelType` |
| Thời hạn trong kết quả | `expire_time` (Unix time, giây) | `ttl` (số giây còn lại); hạn thật nằm trong `sid` |
| Thời hạn `sid` | Cố định 300 giây | Theo từng Publisher (60 đến 86.400 giây, mặc định 300) |
| Ghi nhớ kết quả âm | `negativeTtlS`, tạm dừng 10 giây khi lỗi tạm | Không ghi nhớ; lần gọi sau thử lại |
| Đối ứng segment | `POST /v1/match` | `POST /api/v1/matching/deidentified` (DCR, mTLS) |
| Danh mục segment | `GET /v1/segments` | Viettel cung cấp cho DSP theo kênh DCR |

Các bước nâng cấp:

1. Lấy mã tích hợp mới trên TelcoAds Portal (hoặc nhận từ Viettel).
2. Gỡ thẻ `<script>` của `telcoads-sdk-v2.min.js` và đoạn `init()` cũ, dán nguyên mã tích hợp mới.
3. Kiểm tra Content-Security-Policy (nếu có) theo mục [Lưu ý khi tích hợp](#lưu-ý-khi-tích-hợp).
4. Báo DSP chuyển sang [API đối ứng segment mới](#api-đối-ứng-segment--post-apiv1matchingdeidentified).

### Tự kiểm tra sau khi tích hợp

| Tình huống | Kết quả mong đợi |
|---|---|
| Mở trang bằng 4G/5G Viettel (điện thoại tắt Wi-Fi), gọi `getSid()` | Không có cửa sổ nào hiện ra. `getSid()` trả về một chuỗi `sid` (khác `null`). |
| Gọi lại `getSid()` khi `sid` còn hạn | Trả cùng `sid`, không phát sinh request mạng. `TelcoAdsLive.inspect().source` là `cache`. |
| Mở trang bằng Wi-Fi hoặc mạng khác | `getSid()` trả `null`. Trang và quảng cáo vẫn hoạt động bình thường. |
| `clientId` sai | `getSid()` trả `null`. `TelcoAdsLive.inspect().error` là `UNAUTHORIZED`. |

Sau khi sửa cấu hình, xoá kết quả SDK đã nhớ bằng `localStorage.removeItem("telcoads:sid")` rồi tải lại trang. Khi cần TelcoAds hỗ trợ, gửi kèm `request_id` (trong response ở tab Network của DevTools hoặc `TelcoAdsLive.inspect().body`).

## Tích hợp Backend với TelcoAds API

Phần này áp dụng cho DSP gọi API đối ứng segment từ backend. Điền các giá trị sau theo môi trường TelcoAds cấp:

| Biến | Ví dụ | Ghi chú |
|---|---|---|
| `TELCOADS_DCR_BASE_URL` | `https://{{dcr-host}}` | Base URL API đối ứng segment theo môi trường. Không thêm dấu `/` ở cuối. |
| `DSP_CLIENT_ID` | `{{dsp-client-id}}` | Mã DSP do TelcoAds cấp. |
| `DSP_CLIENT_SECRET` | `{{dsp-client-secret}}` | Bí mật DSP. Lưu trong secret manager, không đưa vào mã nguồn hay log. |
| Chứng chỉ client (mTLS) | tệp chứng chỉ và khoá riêng | Do TelcoAds cấp hoặc ký; dùng khi kết nối TLS tới API đối ứng segment. |

### Quy ước chung

- Giao tiếp qua HTTPS. Request và response dùng JSON UTF-8. API đối ứng segment yêu cầu thêm xác thực TLS hai chiều (mTLS).
- Với POST, gửi header `Content-Type: application/json` và `Accept: application/json`.
- Dùng đúng base URL TelcoAds đã cấp. Credential giữa các môi trường không hoán đổi được.
- `sid` có thời hạn theo cấu hình từng Publisher (mặc định 300 giây). Hết hạn thì không dùng được để đối ứng segment.

API định danh trả lỗi theo dạng JSON:

```json
{
  "error_code": "INVALID_INPUT",
  "error_message": "Dữ liệu đầu vào không hợp lệ",
  "request_id": "04622c5a1a2c427783c100e6e77ea65c"
}
```

API đối ứng segment trả kết quả trong khung chung: `success`, `error_code`, `error_message`, `data` (chỉ có khi thành công).

Nội dung `error_message` có thể thay đổi mà không báo trước. `error_code` là mã để ứng dụng xử lý. `request_id` dùng khi cần TelcoAds hỗ trợ tra soát.

### Danh sách endpoint

| API | Ai gọi | Mục đích | Xác thực |
|---|---|---|---|
| `GET /ident` | SDK của Publisher | Mở phiên định danh qua cổng xác thực, hoặc trả `sid` ngay khi đã có sẵn kết quả | `client_id` Publisher hợp lệ + Origin |
| `GET /ident/result` | SDK của Publisher | Lấy kết quả định danh khi không nhận được `postMessage` (dự phòng) | Đúng Origin và nonce của phiên |
| `POST /api/v1/matching/deidentified` | DSP phía server | Đối ứng segment trong `sid` với segment mục tiêu | mTLS + credential DSP; `sid` còn hợp lệ |

## Đặc tả API

### API Định danh — GET /ident

Mở một phiên định danh cho lượt truy cập. SDK tự thực hiện toàn bộ phần này. Nội dung dưới đây giúp đối tác hiểu luồng, kiểm tra khi tích hợp và đối soát khi có sự cố. Thành công không đồng nghĩa người dùng chắc chắn có segment phù hợp. Kết quả segment lấy ở API đối ứng segment.

Luồng gồm ba bước:

1. SDK gọi `GET /ident`.
2. SDK mở `authorize_url` của cổng xác thực trong iframe ẩn (hoặc cửa sổ bật lên khi `popup: true`). Cổng xác thực nhận diện thuê bao rồi chuyển hướng về TelcoAds.
3. TelcoAds gửi kết quả về trang Publisher qua `postMessage`, đồng thời giữ kết quả 60 giây để SDK lấy qua `GET /ident/result` nếu cần.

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

| Trường | Kiểu | Bắt buộc | Validation | Mô tả |
|---|---|---|---|---|
| `site_id` | string | Có | Không rỗng; không chứa ký tự `~` | Mã website Publisher. |
| `client_id` | string | Có | Publisher đang hoạt động, có dịch vụ khử định danh nguồn VTNET | Mã Publisher được TelcoAds cấp. |
| `nonce` | string | Có | Đúng 24 ký tự hex | Mã ngẫu nhiên của phiên do SDK sinh, dùng để khớp kết quả với đúng phiên đã mở. |
| `channel_type` | string | Không | `website` hoặc `app` | Kênh truy cập. |

```
GET /ident?site_id=news.vn&client_id={{publisher-client-id}}&nonce=9f2c4a7be01d35c68a4b17e2&channel_type=website
```

#### Response thành công — 200 OK

Có hai dạng response 200.

**Dạng 1 — cần qua cổng xác thực** (không có trường `status`):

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

**Dạng 2 — có kết quả ngay** (có trường `status`): kết quả `ok` (đã có `sid` còn hạn) hoặc `no_match` được trả ngay. Cấu trúc giống mục [Kết quả định danh](#kết-quả-định-danh), không cần qua cổng xác thực.

#### Kết quả định danh

Sau khi cổng xác thực xử lý xong, TelcoAds gửi một đối tượng JSON về trang Publisher bằng `postMessage`. Cùng đối tượng này được trả ở response dạng 2 của `/ident` và ở `/ident/result`.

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

`no_match` không phải lỗi. Đó là kết quả hợp lệ khi người dùng không thuộc phạm vi định danh. Hãy rẽ sang quảng cáo không cá nhân hoá.

#### Bảng mã lỗi

Lỗi trả bằng mã HTTP của `GET /ident` và `GET /ident/result`:

| HTTP | `error_code` | Nguyên nhân thường gặp | Xử lý |
|---|---|---|---|
| 400 | `INVALID_INPUT` | Thiếu hoặc rỗng `site_id`, `client_id`; `site_id` chứa ký tự `~`; `nonce` không phải 24 ký tự hex; trang gọi không phải HTTPS (thiếu hoặc sai header Origin). | Sửa tích hợp, không retry cùng dữ liệu. |
| 401 | `UNAUTHORIZED` | `client_id` không tồn tại, không hoạt động hoặc không có quyền Publisher. | Kiểm tra clientId và môi trường. Liên hệ TelcoAds nếu cần. |
| 400 | `STATE_INVALID` | Gọi `/ident/result` từ trang gốc khác hoặc `nonce` khác phiên đã mở. | Không retry. |
| 400 | `STATE_EXPIRED` | `/ident/result`: phiên định danh quá hạn (mặc định 120 giây) hoặc kết quả đã được đọc. | Dừng hỏi; SDK trả `null`. |
| 404 | `IDENT_DISABLED` | Luồng định danh chưa được bật ở môi trường đang gọi. | Liên hệ TelcoAds. |
| 503 | `KDD_UNAVAILABLE` | Publisher chưa được bật dịch vụ khử định danh nguồn VTNET. | Liên hệ TelcoAds. |
| 429 | `RATE_LIMIT_EXCEEDED` | Vượt quá số lượng request định danh cho phép. | SDK trả `null`; lần gọi sau thử lại. |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống. | SDK trả `null`. Ghi nhận `request_id` và liên hệ Viettel khi lỗi kéo dài. |

Lỗi nằm trong Kết quả định danh (`status = error`):

| `error_code` | Nguyên nhân thường gặp |
|---|---|
| `VTNET_TIMEOUT`, `VTNET_AUTH_FAILED`, `VTNET_BAD_RESPONSE` | Lỗi phát sinh khi xác thực thuê bao (phản hồi chậm, bị từ chối, phản hồi không hợp lệ). Danh sách mã có thể thay đổi, không cần xử lý theo từng mã. |
| `DCR_UNAVAILABLE` | Hệ thống dữ liệu segment tạm gián đoạn. |
| `STATE_INVALID` | Phiên định danh không hợp lệ (khác mạng truy cập hoặc đối tác so với lúc mở phiên). |
| `INTERNAL_ERROR` | Lỗi hệ thống. |

SDK tự xử lý các lỗi trên và luôn trả `null`, đối tác không cần tự xử lý. Khi cần hỗ trợ, gửi kèm `request_id` cho TelcoAds.

### Lấy kết quả dự phòng — GET /ident/result

Dùng khi trang không nhận được `postMessage` (iframe hoặc cửa sổ bị chặn, mất thông điệp…). Kết quả được giữ 60 giây, chỉ đọc được một lần và chỉ trả cho đúng trang gốc (Origin) cùng `nonce` đã mở phiên. SDK tự thực hiện bước này: hỏi mỗi 1,5 giây ngay từ khi mở cổng xác thực, dừng khi có kết quả.

#### Endpoint

```
GET {{TELCOADS_BASE_URL}}/ident/result?state_id={{state-id}}&nonce={{nonce}}&channel_type=website
```

#### Tham số query

| Trường | Kiểu | Bắt buộc | Validation | Mô tả |
|---|---|---|---|---|
| `state_id` | string | Có | Đúng giá trị nhận từ `/ident` | Mã phiên định danh. |
| `nonce` | string | Có | Trùng `nonce` đã gửi ở `/ident` | Mã ngẫu nhiên của phiên. |
| `channel_type` | string | Không | `website` hoặc `app` | Kênh truy cập, trùng giá trị đã gửi ở `/ident`. SDK tự gửi. |

#### Response thành công — 200 OK

Response là đối tượng [Kết quả định danh](#kết-quả-định-danh), trong đó `status` có thêm giá trị `pending`: chưa có kết quả, hỏi lại sau. Phiên đã hết hạn hoặc kết quả đã được đọc trả HTTP 400 `STATE_EXPIRED`, dừng hỏi.

```json
{
  "source": "telcoad-ident",
  "status": "pending",
  "error_code": "",
  "error_message": "",
  "request_id": "0a1b2c3d4e5f60718293a4b5c6d7e8f9"
}
```

Mã lỗi HTTP: xem [Bảng mã lỗi](#bảng-mã-lỗi) của API Định danh.

### API Đối ứng segment — POST /api/v1/matching/deidentified

DSP phía server dùng API này để kiểm tra segment nào trong danh sách mục tiêu khớp với người dùng đang có `sid`. API chỉ trả các segment vừa có trong `sid`, vừa nằm trong danh sách gửi lên, vừa đang hoạt động.

Không gọi endpoint này trực tiếp từ trình duyệt: đây là luồng server-to-server. Không ghi `sid` vào log hay gửi sang hệ thống phân tích bên thứ ba.

#### Endpoint và xác thực

```
POST {{TELCOADS_DCR_BASE_URL}}/api/v1/matching/deidentified
X-Client-Id: {{dsp-client-id}}
X-Client-Secret: {{dsp-client-secret}}
Content-Type: application/json
```

Kết nối dùng TLS hai chiều (mTLS) với chứng chỉ client của DSP. Chỉ credential đăng ký với vai trò DSP mới gọi được endpoint này. Không truyền `client_secret` qua query string hay log ứng dụng.

#### Body request

| Trường | Kiểu | Bắt buộc | Validation | Mô tả |
|---|---|---|---|---|
| `sid` | string | Có | Không rỗng; là `sid` TelcoAds đã cấp và còn hiệu lực | Giá trị nhận từ `TelcoAds.getSid()` (trường `ident_token` của API Định danh). |
| `segment_ids` | array\<string\> | Có | Danh sách không rỗng, mỗi mã dạng `SEG-n` và có trong danh mục | Các mã segment cần đối ứng. |

```json
{
  "sid": "{{opaque-sid}}",
  "segment_ids": ["SEG-1001", "SEG-1002", "SEG-1003"]
}
```

#### Response thành công — 200 OK

| Trường | Kiểu | Mô tả |
|---|---|---|
| `success` | boolean | `true` khi thành công. |
| `error_code` | string | `SUCCESS` khi thành công. |
| `error_message` | string | Chuỗi rỗng khi thành công. |
| `data.matched_segment_ids` | array\<string\> | Các segment khớp. Mảng rỗng là kết quả hợp lệ: người dùng không thuộc segment nào bạn yêu cầu. |
| `data.server_time` | string | Thời điểm máy chủ xử lý. |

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

#### Bảng mã lỗi

Khi lỗi: `success = false`, không có `data`.

| HTTP | `error_code` | Nguyên nhân thường gặp | Xử lý |
|---|---|---|---|
| 400 | `INVALID_INPUT` | JSON không hợp lệ; thiếu hoặc rỗng `sid`, `segment_ids`; mã segment sai dạng hoặc không tồn tại. | Sửa request, không retry cùng dữ liệu. |
| 400 | `SID_INVALID` | `sid` sai định dạng hoặc đã bị sửa đổi. | Không retry. |
| 401 / 403 | `CALLER_UNAUTHORIZED` | Thiếu hoặc sai credential, chứng chỉ không khớp, credential không có vai trò DSP. | Kiểm tra credential, chứng chỉ và môi trường; không retry. |
| 403 | `PARTNER_NOT_ALLOWED` | Đối tác trong `sid` không hoạt động hoặc DSP không được phép đối ứng cho đối tác này. | Không retry; liên hệ TelcoAds. |
| 404 | `SID_NOT_FOUND` | `sid` đã hết hạn. | Coi là không đối ứng được; `sid` mới sẽ có ở lượt truy cập sau. |
| 429 | `RATE_LIMITED` | Vượt giới hạn số lượt gọi của DSP. | Retry giới hạn với exponential backoff. |
| 500 | `INTERNAL_ERROR` | Lỗi hệ thống. | Retry giới hạn với exponential backoff; không thành công thì dùng luồng không cá nhân hoá. |

## Xử lý lỗi và retry

| Nhóm lỗi | Ví dụ | Có retry? | Hành động khuyến nghị |
|---|---|---|---|
| Lỗi request | 400 `INVALID_INPUT`, 400 `SID_INVALID` | Không | Sửa dữ liệu hoặc mã tích hợp. |
| Lỗi xác thực, ủy quyền | 401 `UNAUTHORIZED`, 401/403 `CALLER_UNAUTHORIZED`, 400 `STATE_INVALID`, 403 `PARTNER_NOT_ALLOWED`, 503 `KDD_UNAVAILABLE` | Không | Kiểm tra credential, môi trường và quyền tích hợp. |
| Kết quả nghiệp vụ không có dữ liệu | `status` `no_match`, 404 `SID_NOT_FOUND`, `matched_segment_ids` rỗng | Không retry cùng request | Rẽ sang quảng cáo không cá nhân hoá. |
| Lỗi tạm thời phía định danh | 429, lỗi xác thực thuê bao, `STATE_EXPIRED`, `DCR_UNAVAILABLE`, timeout | SDK tự xử lý | SDK trả `null`. Không tự viết vòng lặp gọi `getSid()`. |
| Lỗi tạm thời phía backend | 429 `RATE_LIMITED`, 500 `INTERNAL_ERROR` ở API đối ứng segment | Có, giới hạn | Retry exponential backoff, ví dụ tối đa 2–3 lần. Không để retry làm chậm đường quảng cáo quá ngân sách thời gian của bạn. |

Ví dụ backoff: chờ ngẫu nhiên quanh 100 ms, 300 ms, 900 ms; dừng ngay khi còn ít thời gian xử lý quảng cáo. Không mở lại phiên định danh như cách thay thế cho một kết quả `no_match` hợp lệ.
