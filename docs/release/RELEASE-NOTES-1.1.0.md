# Ghi chú phát hành — Hóa đơn điện tử 1.1.0

Gói: `HoaDonDienTu-1.1.0-win-x86.zip` · Lược đồ cơ sở dữ liệu, trình duyệt nhúng (CefSharp 109.1.110), SQLite, .NET Framework 4.5.2 x86: không đổi so với [1.0.0](RELEASE-NOTES-1.0.0.md), nên các hạn chế của 1.0.0 (chưa có trình cài đặt, chưa ký số, Chromium 109 hết vòng đời...) vẫn áp dụng.

## Điểm mới: nhóm "Dịch vụ công thuế"

Sau khi qua bước bản quyền, ứng dụng hiện **màn chọn nhóm chức năng**: *Tra cứu hóa đơn* (như 1.0.0) hoặc *Dịch vụ công thuế* (cổng `dichvucong.gdt.gov.vn`). Nhóm dùng gần nhất được chọn sẵn; lệnh **Đổi nhóm** trên ribbon cho phép chuyển qua lại mà giữ phiên của nhóm kia (có hỏi xác nhận nếu đang có tác vụ chạy). Một mã kích hoạt dùng cho cả hai nhóm.

Nhóm Dịch vụ công **chỉ đọc** (không nộp hồ sơ, không nộp tiền, không ký số):

- **Đăng nhập:** màn đăng nhập riêng của ứng dụng (MST cố định, ô mật khẩu, ảnh CAPTCHA); người dùng tự nhập mật khẩu và CAPTCHA, ứng dụng không giải CAPTCHA và không lưu mật khẩu/mã phiên.
- **Danh mục thủ tục hành chính (TTHC):** tìm, xem chi tiết, xuất Excel.
- **Tra cứu hồ sơ đã nộp** (trên Dịch vụ công và trên Thuế điện tử), **hồ sơ lưu tạm**, **phản ánh quyết toán đã gửi** (hai kênh) và **thông báo lệ phí trước bạ**; tất cả xuất được Excel.

## Hạn chế đã biết của nhóm Dịch vụ công

1. **Chưa kiểm chứng đầy đủ với dữ liệu thật:** đã thử đăng nhập, danh mục TTHC và hồ sơ đã nộp (một trang). **Chưa kiểm** cột/dòng dữ liệu của hồ sơ lưu tạm, phản ánh quyết toán và thông báo LPTB, vì tài khoản thử không có bản ghi; các mục này hiện cảnh báo "chưa kiểm chứng" trên màn hình và chỉ đọc **trang đầu**.
2. **Đổi trang hồ sơ đã nộp** (nhiều trang) chưa thử: ứng dụng giả định cổng chấp nhận lại mã CAPTCHA của lần tìm; nếu cổng từ chối, ứng dụng báo nhập mã mới, không tự thử lại.
3. Chưa có nút đăng xuất khỏi cổng Dịch vụ công (đóng ứng dụng là hết phiên).
4. Chưa làm: tra cứu TTHC đất đai, mục "Dịch vụ khác".
5. Cổng Dịch vụ công chỉ cho một tab hoạt động mỗi trình duyệt; đừng mở cổng này trong Chrome/Edge cùng lúc khi đang dùng nhóm này.

## Kiểm gói và nâng cấp

Như 1.0.0: so SHA-256 của gói với file `.sha256`, đóng ứng dụng rồi giải nén đè. Dữ liệu kho và cấu hình giữ nguyên.
