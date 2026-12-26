# NXT-Retro-TV

Ứng dụng xem truyền hình & lịch bóng đá **NXT Retro TV** dành cho **TrimUI Brick Pro** (`tg4040`) và **TrimUI Smart Pro S** (`tg5050`) chạy **Stock OS**.

> Bản phát hành công khai chỉ gồm gói cài đặt ứng dụng. Không bao gồm mã nguồn hay công cụ tạo addon.

## Phiên bản 1.4

- **Truyền hình Việt Nam & Quốc tế:** Gom nhóm rõ ràng, ưu tiên kênh yêu thích, hỗ trợ **logo & huy hiệu từng kênh TV** (tự tải logo PNG/JPEG qua Wi-Fi vào `cache/logos/`, hiển thị tức thì huy hiệu màu theo từng đài khi ngoại tuyến). Khắc phục các kênh Anime HLS tách âm-hình kèm phụ đề WebVTT và hỗ trợ `#EXTVLCOPT` (`User-Agent` / `Referer`).
- **Trang chủ 6 mục & Banner 5 giải:** `Đang đá & Hot`, `Lịch các giải`, `Yêu thích`, `TV Việt Nam`, `TV thế giới`, `Cài đặt`. Nhấn **Y** để xoay vòng 5 giải châu Âu; khi giải chưa có trận sắp tới sẽ hiện banner **Arsenal** kèm huy hiệu Pháo thủ.
- **Boost loa tối đa 400%:** Chỉnh `100% / 200% / 300% / 400%` trong **Cài đặt → Boost loa** kèm bộ giới hạn mềm chống rè.
- **Bàn phím tiếng Việt Telex kiểu điện thoại:** Gõ dấu Telex (`s/f/r/x/j/z`, `aa/aw/dd/ee/oo/ow/uw`), nút `?123` mở ký tự đặc biệt.
- **Khởi động & thao tác mượt:** Khắc phục màn hình đen lúc mở app trên Smart Pro S, loại bỏ nháy màn khi chọn cài đặt, bật sẵn tiết kiệm pin `480p` và giải mã phần cứng **CedarC** (tự quay về CPU nếu lỗi).
- **Kho Addon theo từng máy & VPN:** Xem mã máy `NXT-...` ở **Cài đặt → Kho Addon** (xuất sẵn ở `Apps/BongDa/data/device-id.json`), cài tệp `.tvaddon` / `.nxtaddon` từ thẻ nhớ để mở khóa mục **Đang đá & Hot** và hỗ trợ cập nhật danh sách miền từ xa qua `update_url` ký số. Tích hợp sẵn Cloudflare WARP (`wgcf`) và WireGuard cá nhân (`vpn/wg.conf`).

Tải bản cài đặt tại [Releases](https://github.com/SpringThong/NXT-Retro-TV/releases/latest).

## Cài đặt

1. Tắt máy, tháo thẻ microSD và sao lưu thư mục `Apps/BongDa` cũ (nếu đang nâng cấp từ `Sân Cỏ TV 1.0–1.3`).
2. Giải nén gói ZIP bên dưới và chép thư mục `Apps/BongDa` vào thư mục `Apps` trên thẻ nhớ (gộp đè các tệp trùng tên — yêu thích, addon, cấu hình VPN và danh sách IPTV riêng được giữ lại).
3. Lắp thẻ, bật Wi-Fi, đặt đúng giờ Việt Nam (`GMT+7`) rồi mở **Apps → NXT Retro TV**.

| Thiết bị | ROM | Gói cài đặt | SHA-256 |
| --- | --- | --- | --- |
| TrimUI Brick Pro (`tg4040`) & Smart Pro S (`tg5050`) | Stock OS | `NXT-Retro-TV-1.4-TrimUI-Stock.zip` | `5312d0deee11692d9013d483181d0347f8764833345dcf498ec623cb12776599` |

## Lưu ý phần cứng thật

- Bộ giải mã phần cứng **CedarC**, nhiệt độ, thời lượng pin, độ to của mức **Boost loa 400%**, đồng bộ màn hình khi khởi động trên Smart Pro S và đọc mã phần cứng Allwinner (`NXT-...`) cần kiểm chứng trực tiếp trên máy thật vì môi trường giả lập không có các thành phần phần cứng này.
