# AWING Auto-Connect

Ứng dụng Windows tự động đăng nhập lại Wi-Fi cổng **AWING** mỗi khi hết phiên: tự bỏ qua cảnh báo HTTPS-First của Microsoft Edge, tự nhấn **Continue to site** và bấm **KẾT NỐI INTERNET**.

**Nên dùng trong KTX Khu A/B**, nơi Wi-Fi do AWING cung cấp.

> Đây là công cụ cá nhân, **không liên kết với AWING hay iNET**. Repository này chỉ chứa bộ cài và ghi chú phát hành; mã nguồn được quản lý riêng.

## Tải về

**[Tải bản mới nhất](https://github.com/HunHoang1402/awing-auto-connect-releases/releases/latest)**, file `AWINGAutoConnect-Setup.exe`.

## Yêu cầu

- Windows 10 / 11 (64-bit)
- Microsoft Edge và Edge WebView2 Runtime (có sẵn trên Windows 10/11)
- Không cần cài Python, không cần quyền Administrator

## Cài đặt

1. Chạy `AWINGAutoConnect-Setup.exe` (cài cho tài khoản Windows hiện tại).
2. Mở **AWING Auto-Connect** từ Start Menu, bấm nút nguồn tròn **BẬT**.

Bộ cài hiện **chưa được ký số**, nên Windows SmartScreen có thể hiện "Windows protected your PC". Chọn **More info → Run anyway** nếu bạn tin nguồn tải này, và nên kiểm tra SHA-256 như bên dưới.

## Kiểm tra file tải về (SHA-256)

Mỗi release hiển thị SHA-256 của bộ cài ở mục Assets. Đối chiếu bằng PowerShell:

```powershell
Get-FileHash .\AWINGAutoConnect-Setup.exe -Algorithm SHA256
```

Hai chuỗi trùng khớp nghĩa là file còn nguyên vẹn.

## Cập nhật

Ứng dụng tự kiểm tra bản stable mới ở trang Releases khi mở và mỗi 6 giờ, tải nền và kiểm tra SHA-256. Khi nút **Restart to Update** xuất hiện, bấm để cài bản mới.

## Giới hạn đã biết

Router AWING giữ yêu cầu đăng nhập khoảng 10–16 giây trước khi cấp Internet, nên sau khi hết phiên (15 phút) vẫn mất khoảng 11–13 giây để có mạng lại. Đây là độ trễ phía AWING, ứng dụng không rút ngắn được.

## Ghi chú phát hành

Xem từng phiên tại trang [Releases](https://github.com/HunHoang1402/awing-auto-connect-releases/releases).
