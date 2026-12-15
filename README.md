# Kotoba — Học tiếng Nhật N5 → N1

Kotoba là trang web tĩnh, tiếng Việt, dành cho người học tiếng Nhật. Trang chính chia lối vào theo cấp JLPT N5–N1, phát âm, học tiếp và luyện tập; mỗi cấp mở một màn khu học riêng. Giao diện và tiến độ học được lưu trực tiếp trong trình duyệt, không cần tài khoản hay máy chủ.

## Đang có

- Bảng Hiragana và Katakana, mẹo ghi nhớ, ví dụ và phát âm bằng Speech Synthesis.
- Thẻ ghi nhớ, câu hỏi trắc nghiệm, khung luyện viết và hướng dẫn thứ tự nét.
- Theo dõi số ký tự đã thuộc bằng `localStorage`.
- Lộ trình N5 gồm 25 bài theo trình tự Minna no Nihongo I và một bài tổng ôn; mỗi bài có 20 từ vựng, công thức chính và công thức bổ sung được giải thích từng bước, câu mẫu có bản dịch, bốn ví dụ nghe được, lưu ý lỗi thường gặp, luyện nói và bài ôn 22 câu.
- Luyện nhắc lại bằng micro qua nhận diện giọng Nhật của trình duyệt (SpeechRecognition). Điểm hiển thị là độ khớp văn bản được nhận diện, không phải phân tích âm vị hay chứng nhận phát âm chuẩn.
- Tiến độ bài học và lần luyện nói gần nhất được lưu trong `localStorage` trên thiết bị hiện tại.
- N4, N3, N2 và N1 hiện có màn định hướng kỹ năng; nội dung bài học sẽ được triển khai theo từng cấp.

## Chạy tại máy

Mở `index.html` trong trình duyệt. Đây là project HTML/CSS/JavaScript thuần, không cần cài đặt.

## Xuất bản GitHub Pages

Workflow trong `.github/workflows/pages.yml` tự xuất bản thư mục gốc lên GitHub Pages sau khi bật Pages dùng GitHub Actions trong phần Settings → Pages của repository.

## Luyện nói

Mở trang qua HTTPS (GitHub Pages), dùng trình duyệt hỗ trợ `SpeechRecognition` như Chrome và cấp quyền micro. Tính năng chuyển tiếng nói thành văn bản có thể cần kết nối mạng và phụ thuộc dịch vụ nhận diện của trình duyệt. Trình duyệt không hỗ trợ API sẽ báo rõ và không có nút chấm điểm.

## Ghi công

Dữ liệu thứ tự nét chữ có ghi công KanjiVG và được cấp phép CC BY-SA 3.0. Thư viện không dùng framework; font có thể tải từ Google Fonts khi có kết nối mạng.
