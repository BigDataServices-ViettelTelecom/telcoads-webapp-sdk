# TelcoAds Web SDK

**Tiếng Việt** · [English](README.en.md) · [Hướng dẫn tích hợp đầy đủ](docs/integration-guide.md)

Web SDK **v3.1.0** lấy mã `sid` để website gửi cùng yêu cầu quảng cáo. Mỗi Publisher đăng ký một dịch vụ với Viettel. Dịch vụ này quyết định loại mã và API đối ứng của nền tảng mua quảng cáo (DSP). Dịch vụ chính là **Khử định danh qua VAAA**.

| Dịch vụ đăng ký | Cấu hình SDK | SDK lấy `sid` | Backend DSP đối ứng |
|---|---|---|---|
| **Khử định danh qua VAAA** (dịch vụ chính) | `mode: 'kdd'`, `numberSource: 'vaaa'` | `POST /identify` | `POST /api/v1/matching/deidentified` |
| Định danh qua VAAA | `mode: 'vaaa'` | `POST /identify` | `POST /v1/match` |
| Khử định danh qua VTNET (tuỳ chọn) | `mode: 'kdd'`, `numberSource: 'vtnet'` | `GET /ident` | `POST /api/v1/matching/deidentified` |

| Công việc | Hướng dẫn |
|---|---|
| Nhúng SDK lần đầu | [Tích hợp website từng bước](docs/integration-guide.md#tích-hợp-website-với-web-sdk) |
| Kết nối backend DSP | [Gửi mã và đọc kết quả đối ứng](docs/integration-guide.md#tích-hợp-backend-với-telcoads-api) |
| Nâng cấp từ v2.0.1 hoặc v3.0 | [Cập nhật mã tích hợp và kiểm tra API](docs/integration-guide.md#nâng-cấp-từ-v30) |
| Kiểm tra khi không lấy được mã | [Các tình huống kiểm thử](docs/integration-guide.md#tự-kiểm-tra-sau-khi-tích-hợp) · [Tra lỗi](docs/integration-guide.md#tìm-nguyên-nhân-khi-không-có-sid) |

Mã tích hợp v3.0 dùng `mode: 'kdd'` và thiếu `numberSource` vẫn chạy qua VTNET. Để chuyển sang Khử định danh qua VAAA, thay toàn bộ mã cũ bằng mã tích hợp mới do đầu mối TelcoAds gửi. DSP giữ nguyên API `/deidentified`.

## Thử trên website

1. Gửi đầu mối TelcoAds danh sách domain sẽ nhúng SDK (gồm `www`, subdomain, staging). Viettel gửi lại mã tích hợp, gồm thẻ tải SDK và lệnh `TelcoAds.init(...)`.
2. Thay đoạn mẫu tương ứng trong [trang HTML thử nghiệm](examples/basic-website/index.html). Giữ nguyên địa chỉ tải, `integrity` và cấu hình trong mã tích hợp. SDK không cần cài thư viện hay biên dịch.
3. Mở trang qua HTTPS trên điện thoại dùng 4G/5G Viettel tại Việt Nam, tắt Wi-Fi. Trang gọi `TelcoAds.getSid()` và hiển thị kết quả.

| Kết quả của `getSid()` | Cách website gửi yêu cầu quảng cáo |
|---|---|
| Chuỗi `sid` | Website gắn mã vào trường do DSP quy định. |
| `null` | Website gửi yêu cầu quảng cáo không kèm trường `sid`. Kết quả này thường gặp khi người dùng truy cập qua Wi-Fi hoặc mạng khác. |

Không chặn hiển thị trang để chờ SDK. Xem [ví dụ giới hạn thời gian chờ](docs/integration-guide.md#3-gắn-sid-vào-yêu-cầu-quảng-cáo). Chỉ backend DSP gọi API đối ứng nhóm đối tượng. Không đưa thông tin xác thực của DSP lên website.

## Tệp phát hành

Khi tự lưu trữ SDK, dùng [telcoads-live-sdk.min.js](dist/telcoads-live-sdk.min.js) tại tag `v3.1.0`. Giá trị kiểm tra tính toàn vẹn của tệp này là

```html
integrity="sha384-MoCucIlysHHRiGvxGnsCNLkEWrH0qg3hSC72Z2A6SOXmNNPPDroSH6FoNnV1mJaO"
```

[Tham số khởi tạo](docs/integration-guide.md#tham-số-init) · [Cấu hình CSP](docs/integration-guide.md#cấu-hình-csp) · [Cách SDK lưu mã](docs/integration-guide.md#hành-vi-sdk)

## Hỗ trợ

Khi báo lỗi cho đầu mối tích hợp TelcoAds, gửi kèm `request_id` nếu có. Không gửi `sid` hoặc khoá bí mật.

[Lịch sử thay đổi](CHANGELOG.md) · [Giấy phép](LICENSE)
