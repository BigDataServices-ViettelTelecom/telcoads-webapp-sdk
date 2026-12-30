# TelcoAds Web SDK

**Tiếng Việt** · [English](README.en.md) · [Hướng dẫn tích hợp đầy đủ](docs/integration-guide.md)

Web SDK **v4.0.0** lấy mã `sid` để website gửi cùng yêu cầu quảng cáo. SDK gọi một API duy nhất là `GET /ident` cho cả ba dịch vụ: Định danh qua VAAA, Khử định danh qua VAAA và Khử định danh qua VTNET. Máy chủ TelcoAds chọn luồng theo dịch vụ đã cấu hình cho Publisher, nên mã tích hợp giống nhau. Backend DSP đối ứng segment qua `POST /v1/match`, ký JWS.

> **Điều kiện sử dụng.** SDK v4.0.0 chỉ chạy đúng khi máy chủ định danh ở môi trường của bạn đã được Viettel nâng cấp. Khi chưa có thông báo của Viettel, giữ nguyên SDK và mã tích hợp đang chạy ([v3.1.0](https://github.com/BigDataServices-ViettelTelecom/telcoads-webapp-sdk/releases/tag/v3.1.0)).

| Công việc | Hướng dẫn |
|---|---|
| Nhúng SDK lần đầu | [Tích hợp website từng bước](docs/integration-guide.md#tích-hợp-website-với-web-sdk) |
| Kết nối backend DSP | [Cấp chứng chỉ, ký JWS và đọc kết quả đối ứng](docs/integration-guide.md#tích-hợp-backend-với-telcoads-api) |
| Nâng cấp từ v3.0, v3.1 | [Thay SDK và mã tích hợp](docs/integration-guide.md#nâng-cấp-từ-v30-v31) |
| Nâng cấp từ v2.0.1 | [Thay SDK, mã tích hợp và cách DSP xác thực](docs/integration-guide.md#nâng-cấp-từ-web-sdk-v201) |
| Kiểm tra khi không lấy được mã | [Các tình huống kiểm thử](docs/integration-guide.md#tự-kiểm-tra-sau-khi-tích-hợp) · [Tra lỗi](docs/integration-guide.md#tìm-nguyên-nhân-khi-không-có-sid) |

## Thử trên website

1. Nhận mã tích hợp từ Viettel, gồm thẻ tải SDK và lệnh `TelcoAds.init(...)`.
2. Thay đoạn mẫu tương ứng trong [trang HTML thử nghiệm](examples/basic-website/index.html). Chỉ sửa `siteId`, giữ nguyên các giá trị còn lại. SDK không cần cài thư viện hay biên dịch.
3. Mở trang qua HTTPS trên điện thoại dùng 4G/5G Viettel, tắt Wi-Fi. Trang gọi `TelcoAds.getSid()` và hiển thị kết quả.

| Kết quả của `getSid()` | Cách website gửi yêu cầu quảng cáo |
|---|---|
| Chuỗi `sid` | Website gắn mã vào trường đã thống nhất với DSP. |
| `null` | Website gửi yêu cầu quảng cáo không kèm trường `sid`. Kết quả này thường gặp khi người dùng truy cập qua Wi-Fi hoặc mạng khác. |

Không chặn hiển thị trang để chờ SDK. Xem [ví dụ giới hạn thời gian chờ](docs/integration-guide.md#3-gắn-sid-vào-yêu-cầu-quảng-cáo). Chỉ backend DSP gọi API đối ứng segment. Không đưa khoá của DSP lên website.

## Tệp phát hành

Khi tự lưu trữ SDK, dùng [telcoads-live-sdk.min.js](dist/telcoads-live-sdk.min.js) tại tag `v4.0.0`. Giá trị kiểm tra tính toàn vẹn của tệp này là

```html
integrity="sha384-hgOEKMfa+6A+F9Ns4YuXB0sbv/OFc2u4K0P7kTBfpWQCcpXiPaLnjdDWub4rFItw"
```

[Tham số khởi tạo](docs/integration-guide.md#tham-số-init) · [Cấu hình CSP](docs/integration-guide.md#cấu-hình-csp) · [Cách SDK lưu mã](docs/integration-guide.md#hành-vi-sdk)

## Hỗ trợ

Khi báo lỗi cho đầu mối tích hợp TelcoAds, gửi kèm `request_id` nếu có. Không gửi `sid` hoặc khoá bí mật.

[Lịch sử thay đổi](CHANGELOG.md) · [Giấy phép](LICENSE)
