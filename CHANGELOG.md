# Changelog

Định dạng dựa theo [Keep a Changelog](https://keepachangelog.com/), versioning theo [SemVer](https://semver.org/).

## [4.0.0] - 2026-12-29

Một mã tích hợp dùng chung cho cả ba dịch vụ định danh. Tài liệu tích hợp bản 4.0 (29/12/2026).

### Website

- Mã tích hợp chỉ còn `siteId`, `clientId` và `endpoint`. Các tham số `mode`, `numberSource`, `partnerId` không cần khai. Đoạn `init()` cũ có các tham số này vẫn chạy.
- Khi dịch vụ của Publisher thay đổi, website không phải thay mã tích hợp.
- SDK lấy `sid` qua `GET /ident` cho cả ba dịch vụ. `endpoint` kết thúc bằng `/ident`.
- `negativeTtlS` áp dụng cho cả ba dịch vụ. SDK tạm nghỉ sau HTTP 401, 404 hoặc `no_match`.
- `TelcoAds.getSid()` và cách gắn `sid` vào yêu cầu quảng cáo không đổi.

### Backend DSP

- Cả ba dịch vụ đối ứng segment qua `POST /v1/match`, xác thực bằng chữ ký JWS. API này thay cho `POST /api/v1/matching/deidentified`.
- Trường gửi là `requested_smg_ids`, trường nhận là `matched_smg_ids`.

### Tài liệu

- Bổ sung quy trình cấp chứng chỉ DSP, cách tạo JWS, cấu hình CSP, các bước nâng cấp từ v3.0, v3.1 và câu hỏi thường gặp.

## [3.1.0] - 2026-12-21

- SDK bổ sung Định danh qua VAAA và Khử định danh qua VAAA. Cả hai dùng `POST /identify`, không mở cổng xác thực.
- Với `mode: 'kdd'`, tham số `numberSource` xác định nguồn VAAA hoặc VTNET. Mã nhúng v3.0 thiếu tham số này vẫn dùng VTNET.
- Với VAAA, SDK tạm ngừng gửi yêu cầu sau HTTP 401 hoặc 404 trong `negativeTtlS` giây (mặc định 60). SDK kiểm tra nguồn VAAA hoặc VTNET trước khi dùng lại mã đã lưu.
- DSP giữ `POST /v1/match` cho Định danh qua VAAA và dùng `POST /api/v1/matching/deidentified` qua DCR cho hai dịch vụ Khử định danh.

## [3.0.0] - 2026-12-21

Luồng khử định danh qua nguồn VTNET. Tài liệu tích hợp bản 3.1 (21/12/2026).

### Added

- `dist/telcoads-live-sdk.min.js`: SDK cho luồng khử định danh. `sid` là mã khử định danh chứa sẵn tập segment và thời hạn.
- Tham số `init()` mới: `endpoint`, `mode`, `partnerId` (lấy từ mã tích hợp TelcoAds Portal), `vtnetTimeoutMs`, `popup`, `onAuthUrl`, `apiKey`, `channelType`.
- `TelcoAdsLive.inspect()` để xem nguyên nhân lần gọi `getSid()` gần nhất.
- Thời hạn `sid` cấu hình theo từng Publisher (60 đến 86.400 giây, mặc định 300).
- API đối ứng segment `POST /api/v1/matching/deidentified` (DCR, mTLS) trong `docs/integration-guide.md`.
- Hướng dẫn nâng cấp từ v2.0.1.

### Changed

- Kết quả định danh trả `ttl` (số giây còn lại) thay cho `expire_time`.
- `timeoutMs` mặc định 15000 ms.
- Không ghi nhớ kết quả âm. Lần gọi `getSid()` sau luôn thử lại.
- `docs/integration-guide.md`, `docs/integration-guide.en.md`, README và `examples/basic-website` cập nhật cho v3.

### Removed

- `dist/telcoads-sdk-v2.min.js` (SDK v2). Đối tác ghim tag `@v2.0.1` vẫn tải được file cũ từ tag đó.
- Tham số `identUrl`, `authTimeoutMs`, `negativeTtlS`, `debug` (chỉ có ở v2).
- `POST /v1/match` và `GET /v1/segments` khỏi tài liệu. Danh mục segment do Viettel cung cấp cho DSP theo kênh DCR.

### Không đổi

- `TelcoAds.init()`, `TelcoAds.getSid()`, khoá localStorage `telcoads:sid`.

## [2.0.1] - 2026-10-14

### Changed

- SDK luôn xác thực qua iframe, không mở cửa sổ bật lên trong mọi trường hợp (kể cả khi `getSid()` được gọi trong thao tác của người dùng).
- `authTimeoutMs` mặc định 8000 ms.

### Removed

- Tham số `popup` và `onAuthUrl`. Cấu hình cũ có truyền hai tham số này vẫn chạy bình thường (SDK bỏ qua), không cần sửa.

## [2.0.0] - 2026-10-13

### Added

- `dist/telcoads-sdk-v2.min.js`: định danh qua cổng xác thực của nhà mạng (`GET /ident`, dự phòng `GET /ident/result`).
- Tham số `init()` mới: `identUrl`, `popup`, `onAuthUrl`, `authTimeoutMs`.
- Hướng dẫn nâng cấp từ v1 và bảng tự kiểm tra trong `docs/integration-guide.md`.

### Changed

- `docs/integration-guide.md` cập nhật cho SDK v2.
- SDK v1 (`POST /identify`) ngừng hoạt động; đối tác đang dùng v1 cần nâng cấp.
- `examples/basic-website` chuyển sang SDK v2, ghim tag `v2.0.0` kèm `integrity`.

### Removed

- `dist/telcoads-sdk.min.js` (SDK v1).
- Tham số `endpoint`, `channelType`, `devIp` (chỉ có ở v1).

### Không đổi

- `TelcoAds.getSid()`, khoá localStorage `telcoads:sid`.

## [1.0.0] - 2026-08-22

### Added

- Phát hành đầu tiên `telcoads-sdk.min.js`: `TelcoAds.init()` và `TelcoAds.getSid()`.
- Tài liệu tích hợp API backend (`/identify`, `/v1/segments`, `/v1/match`) tại `docs/integration-guide.md`.
- Ví dụ tích hợp cơ bản tại `examples/basic-website`.
