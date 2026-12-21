# TelcoAds Web SDK

**Tiếng Việt** · [English](README.en.md) · [Hướng dẫn tích hợp đầy đủ](docs/integration-guide.md)

Web SDK **v3.0.0** giúp website lấy mã khử định danh (`sid`) để gửi cùng yêu cầu quảng cáo. Backend của nền tảng mua quảng cáo (DSP) dùng mã này để kiểm tra người dùng thuộc nhóm đối tượng nào của chiến dịch.

| Việc bạn cần làm | Hướng dẫn |
|---|---|
| Nhúng SDK lần đầu | [Tích hợp website từng bước](docs/integration-guide.md#tích-hợp-website-với-web-sdk) |
| Kết nối backend DSP | [Gửi mã và đọc kết quả đối ứng](docs/integration-guide.md#tích-hợp-backend-với-telcoads-api) |
| Chuyển từ v2.0.1 | [Thay mã nhúng và cập nhật API](docs/integration-guide.md#nâng-cấp-từ-web-sdk-v201) |
| Kiểm tra khi không lấy được mã | [Các tình huống kiểm thử](docs/integration-guide.md#tự-kiểm-tra-sau-khi-tích-hợp) · [Tra lỗi](docs/integration-guide.md#tìm-nguyên-nhân-khi-không-có-sid) |

## Thử trên website

1. Vào **TelcoAds Portal → Quản lý đối tác → Cấu hình dịch vụ → Cấp SDK**. Sao chép mã nhúng của Publisher, gồm thẻ tải SDK và lệnh `TelcoAds.init(...)`.
2. Thay đoạn mẫu tương ứng trong [trang HTML thử nghiệm](examples/basic-website/index.html). Giữ nguyên địa chỉ tải, `integrity` và cấu hình của Portal. SDK không cần cài thư viện hay biên dịch.
3. Mở trang qua HTTPS trên điện thoại dùng 4G/5G Viettel tại Việt Nam, tắt Wi-Fi. Trang gọi `TelcoAds.getSid()` và hiển thị kết quả.

| Kết quả của `getSid()` | Cách website gửi yêu cầu quảng cáo |
|---|---|
| Chuỗi `sid` | Website gắn mã vào trường do DSP quy định. |
| `null` | Website vẫn gửi yêu cầu quảng cáo và bỏ trường `sid`. Đây là kết quả thường gặp khi truy cập qua Wi-Fi hoặc mạng khác. |

Không chặn hiển thị trang để chờ SDK. Xem [ví dụ giới hạn thời gian chờ](docs/integration-guide.md#3-gắn-sid-vào-yêu-cầu-quảng-cáo). Chỉ backend DSP gọi API đối ứng nhóm đối tượng. Không đưa thông tin xác thực của DSP lên website.

## Tệp phát hành

Nếu tự lưu trữ SDK, dùng [telcoads-live-sdk.min.js](dist/telcoads-live-sdk.min.js) tại tag `v3.0.0`. Giá trị kiểm tra tính toàn vẹn của tệp này là

```html
integrity="sha384-n5l8MUtON6A8u6q585q38a9kLMq3gjEec1qc6AQGaSXqC6GsvhH6uPMe9E+zj/+1"
```

[Tham số khởi tạo](docs/integration-guide.md#tham-số-init) · [Cấu hình CSP](docs/integration-guide.md#cấu-hình-csp) · [Cách SDK lưu mã](docs/integration-guide.md#hành-vi-sdk)

## Hỗ trợ

Khi báo lỗi cho đầu mối tích hợp TelcoAds, gửi kèm `request_id` nếu có. Không gửi `sid` hoặc khoá bí mật.

[Lịch sử thay đổi](CHANGELOG.md) · [Giấy phép](LICENSE)
