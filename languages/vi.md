# Telegram Bot xác minh nhóm · Hướng dẫn sử dụng

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · **Tiếng Việt** · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Quản lý quyền truy cập nhóm, từ khóa, lời chào, cài đặt sẵn chia sẻ và mở và đóng phiên trên Telegram và web. Truy cập phụ thuộc vào quyền của chủ sở hữu và quản trị.

[Trang sản phẩm](https://krgbot.com/intl/vi/bots/groupguard?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=groupguard_vi) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Tất cả bot](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/vi.md)

## Tính năng

- Chọn sự khớp chính xác hoặc một phần từ khóa, nhiều câu trả lời, vai trò phù hợp và trạng thái kích hoạt.
- Cấu hình đến năm thông điệp chào mừng với nội dung riêng biệt, phương tiện truyền thông, nút và thời gian trì hoãn xóa.
- Lưu mặc định từ khóa và chào mừng và liên kết nhóm cho cập nhật trực tiếp.
- Thiết lập riêng văn bản và hình ảnh thông báo bắt đầu và kết thúc phiên. Lưu, xem trước và chạy các hành động nhóm thủ công.
- Kiểm tra chi tiết nhóm và quyền truy cập bot, ghim tin nhắn, tạo hoặc cập nhật liên kết mời và tải lại thông tin.
- Người sở hữu quản lý ID quản trị và thông điệp khởi động toàn cầu. Người quản trị chỉ quản lý các nhóm được gán.

## Hướng dẫn sử dụng

### 1. Thao tác hằng ngày

Vào bot mẹ từ lối tạo kiểm tra nhóm, sao chép theo hướng dẫn và đăng nhập bằng khóa đúng bot. Thêm bot của mình vào nhóm với quyền quản trị cần thiết. Quyền sở hữu nhóm được xác minh bằng chủ nhóm Telegram thực. Chủ sở hữu cấp hoặc thu hồi quản trị theo Telegram UID, quản lý liên kết tài khoản web với UID thực. Quản trị viên chỉ quản lý nhóm được giao, không thêm quản trị viên hay đổi khởi động toàn cục. Chọn nhóm kiểm tra quyền; kiểm tra chỉ làm mới xác minh, gỡ nhóm bỏ cấu hình nhóm của phiên bản hiện tại.

### 2. Tin nhắn và cài đặt

Từ khóa chính xác khớp toàn tin; mờ khớp nội dung chứa từ. Chọn danh tính kích hoạt cho trả lời quản trị. Thử một nhóm rồi lưu mẫu đa nhóm. Mỗi từ có nhiều trả lời riêng với kiểu khớp, mọi người/quản trị, bật tắt, chữ, nút và media. Tối đa năm lời chào có số giây dọn riêng; 0 giữ lại. Liên kết trực tiếp mẫu khiến sửa áp dụng mọi nhóm liên kết. Xóa giữ tên liên kết nhưng ngưng từ khóa và chào; tạo lại cùng tên hoạt động lại. Kiểm tra phạm vi và xác nhận xóa sạch hay thao tác chính xác hàng loạt. Cấu hình bắt đầu và kết thúc buổi học riêng về chữ, ảnh, nút. Lưu, xem trước, xác nhận rồi chạy thủ công; giữ cấm nói riêng có sẵn. Ảnh 10 MiB; ảnh động, video, tài liệu, âm thanh, giọng nói 50 MiB; tổng mỗi phiên bản 100 MiB. Xem trước sau tải lên, tự liên kết ID bot; có thể dùng media đã lưu cùng phiên bản. Nút http, https, tg hoặc callback gốc xếp theo hàng; nâng cao giữ JSON hai chiều gốc. Theo quy tắc gốc, khởi động và buổi học giữ cấu hình nhưng không hiện nút JSON. Hỗ trợ emoji thường, không hỗ trợ Emoji tùy chỉnh trả phí.

### 3. Kiểm tra và phân quyền

Kiểm tra phiên bản, nhóm và quyền trước thao tác. Ghim, mời và đổi quyền cần quyền Telegram tương ứng; lưu hoặc liên kết thành công không chứng minh quyền hiện tại. Không thấy nhóm: kiểm tra bot còn trong nhóm và chủ nhóm thực rồi kiểm tra lại. Ghim cần ID tin thật trong nhóm; có mời tạm, cập nhật mời, reload. Đang xếp hàng vẫn phải chờ kết quả giao Telegram. Đặt lại chỉ xóa cấu hình kiểm tra nhóm của phiên bản hiện tại, cần chữ xác nhận chỉ định; không ảnh hưởng phiên bản khác hay tài khoản nền tảng. Lỗi giữ nháp; xung đột phải đọc lại và kiểm tra trước lưu.

## Câu hỏi thường gặp

### Ai có thể quản lý nhóm?

Người sở hữu quản lý thông điệp khởi động toàn cầu, truy cập quản trị và liên kết giữa tài khoản web và ID người dùng Telegram thực. Người quản trị chỉ quản lý các nhóm được gán.

### Từ khóa và lời chào có bao gồm phương tiện truyền thông không?

Tải lên hoặc sử dụng lại phương tiện từ thực thể này. Lưu và xem trước. Hỗ trợ nút khác nhau. Thông điệp khởi động và thông điệp mở và đóng phiên không hiển thị nút JSON.

### Những nhóm nào bị ảnh hưởng bởi những thay đổi trong mặc định?

Kiểm tra tất cả các nhóm liên kết trước khi sửa vì các thay đổi sẽ áp dụng ngay lập tức. Xoá một định sẵn sẽ để lại tên của nó được liên kết. Tái tạo nó với cùng một tên sẽ kích hoạt nó lại.

### Tại sao việc ghim hay tạo liên kết mời thất bại?

Kiểm tra xem bot vẫn còn trong nhóm và có quyền quản trị cần thiết. Thông điệp ID phải thuộc về nhóm mục tiêu. Lưu cài đặt không thể cấp quyền cho Telegram.
