# TelcoAds Web SDK

**Tiếng Việt** · [English](README.en.md) · [Hướng dẫn tích hợp đầy đủ](docs/integration-guide.md)

Website dùng Web SDK **v4.0.0** để lấy mã `sid` và gửi kèm trong yêu cầu quảng cáo. Publisher nhúng đoạn mã do Viettel cấp, khởi tạo SDK bằng `TelcoAds.init()` và gọi `TelcoAds.getSid()` khi cần lấy mã. Máy chủ DSP ký từng yêu cầu bằng JWS và gọi `POST /v1/match` để đối chiếu các nhóm đối tượng (segment).

SDK gọi một API duy nhất là `GET /ident` cho cả ba dịch vụ: Định danh qua VAAA, Khử định danh qua VAAA và Khử định danh qua VTNET. Máy chủ TelcoAds chọn luồng xử lý theo dịch vụ đã cấu hình cho Publisher, nên mã nhúng của cả ba dịch vụ giống nhau.

| Công việc | Hướng dẫn |
|---|---|
| Nhúng SDK lần đầu | [Tích hợp website từng bước](docs/integration-guide.md#tích-hợp-website-với-web-sdk) |
| Kết nối máy chủ DSP | [Cấp chứng chỉ, ký JWS và đọc kết quả đối chiếu](docs/integration-guide.md#tích-hợp-backend-với-telcoads-api) |
| Nâng cấp từ v3.0 hoặc v3.1 | [Thay SDK và mã nhúng](docs/integration-guide.md#nâng-cấp-từ-v30-v31) |
| Nâng cấp từ v2.0.1 | [Thay SDK, mã nhúng và phương thức xác thực của DSP](docs/integration-guide.md#nâng-cấp-từ-web-sdk-v201) |
| Kiểm tra khi không lấy được mã | [Các tình huống kiểm thử](docs/integration-guide.md#tự-kiểm-tra-sau-khi-tích-hợp) · [Tra lỗi](docs/integration-guide.md#tìm-nguyên-nhân-khi-không-có-sid) |

## Thử trên website

1. Nhận mã nhúng do Viettel cấp, gồm thẻ tải SDK và lệnh `TelcoAds.init(...)`.
2. Thay đoạn mã mẫu trong [trang HTML thử nghiệm](examples/basic-website/index.html) bằng mã nhúng vừa nhận. Chỉ sửa `siteId` và giữ nguyên các giá trị còn lại. Bạn không cần cài thêm thư viện hay biên dịch SDK.
3. Trên điện thoại, tắt Wi-Fi, bật 4G/5G Viettel rồi mở trang qua HTTPS. Trang sẽ gọi `TelcoAds.getSid()` và hiển thị kết quả.

| Kết quả của `getSid()` | Cách website gửi yêu cầu quảng cáo |
|---|---|
| Chuỗi `sid` | Website gửi mã trong trường đã thống nhất với DSP. |
| `null` | Website vẫn gửi yêu cầu quảng cáo nhưng bỏ trường `sid`. Kết quả này thường gặp khi người dùng truy cập qua Wi-Fi hoặc mạng khác. |

Không đợi SDK trả kết quả mới hiển thị trang. Xem [ví dụ về cách giới hạn thời gian chờ](docs/integration-guide.md#3-gắn-sid-vào-yêu-cầu-quảng-cáo). Chỉ máy chủ DSP gọi API đối chiếu nhóm đối tượng. Không đưa khóa của DSP lên website.

## Tệp phát hành

Nếu tự lưu trữ SDK, hãy dùng tệp [telcoads-live-sdk.min.js](dist/telcoads-live-sdk.min.js) ở tag `v4.0.0`. Dùng giá trị dưới đây để kiểm tra tính toàn vẹn của tệp.

```html
integrity="sha384-hgOEKMfa+6A+F9Ns4YuXB0sbv/OFc2u4K0P7kTBfpWQCcpXiPaLnjdDWub4rFItw"
```

[Tham số khởi tạo](docs/integration-guide.md#tham-số-init) · [Cấu hình CSP](docs/integration-guide.md#cấu-hình-csp) · [Cách SDK lưu mã](docs/integration-guide.md#hành-vi-sdk)

## Hỗ trợ

Khi báo lỗi cho bộ phận hỗ trợ tích hợp của TelcoAds, hãy gửi kèm `request_id` nếu có. Không gửi `sid` hoặc khóa bí mật.

[Lịch sử thay đổi](CHANGELOG.md) · [Giấy phép](LICENSE)
