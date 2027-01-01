# TANIC-NewUpdate

Kênh cập nhật chính thức các phần mềm **TANIC Technology**. Kho này chỉ chứa **bản cài đặt** và tệp thông tin cập nhật có **chữ ký số TANIC**; không chứa mã nguồn.

| Ứng dụng | Thư mục | Release |
|---|---|---|
| TANIC Multiview | [`multiview/`](multiview/) | `multiview-v…` |
| TANIC AI Router | [`ai-router/`](ai-router/) | `ai-router-v…` |
| TANIC Print | [`print/`](print/) | `print-v…` |
| BANFERT Kho & Giao hàng | [`banfert/`](banfert/) | `banfert-v…` |

## Tải bản cài

Xem mục **Releases** bên phải, chọn bản mới nhất của ứng dụng (tag bắt đầu bằng tên ứng dụng), tải tệp `…-Setup-x64.exe`.

## Dành cho phần mềm

Phần mềm TANIC đã cài tự đọc `<thư mục>/latest.json` (ví dụ `multiview/latest.json`) mỗi 6 giờ.
Tệp được ký Ed25519; phần mềm chỉ cài bản đúng chữ ký TANIC, đúng kích thước và mã SHA-256.

**Không sửa tay các tệp `latest.json`**: sửa là hỏng chữ ký, máy khách sẽ từ chối. Các tệp này do workflow phát hành của từng ứng dụng cập nhật tự động.

© 2026 Tanic.vn All Rights Reserved
