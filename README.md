# Bé Tập Nói — Sách Côn Trùng

Sách tranh tương tác song ngữ Việt–Anh cho bé 3–6 tuổi. Cuốn 2 của dòng "Bé Tập Nói" (cuốn 1: Sách Rau Củ).

## Nội dung

- 14 bạn côn trùng: Bướm, Ong Mật, Bọ Rùa, Kiến, Đom Đóm, Chuồn Chuồn, Ve Sầu, Dế Mèn, Châu Chấu, Bọ Ngựa, Bọ Cánh Cứng, Tằm, Bướm Đêm, Sâu Bướm.
- Mỗi bạn 6 tab: Lớn Lên / Cơ Thể / Tiếng Kêu / Nơi Sống / Ích Lợi / Mùa — kèm giọng đọc, nhạc nền riêng và tiếng kêu thật từng bạn.
- Tương tác: cho sâu ăn lá hóa bướm, chạm đom đóm sáng đèn, tô màu nét mềm.
- 6 trò chơi: Đố Bé Biết, Nghe Tiếng Đoán Bạn, Ghép Bóng, Ghép Hình, Đếm Số, Bắt Vào Lọ.
- Song ngữ: chọn Việt hoặc English từ bìa, chọn tiếng nào chỉ hiện và chỉ đọc tiếng đó (324 clip giọng thu sẵn).

## Bán hàng

- Freemium: miễn phí 3 bạn đầu (Bướm, Ong Mật, Bọ Rùa) + trò Đố Bé Biết.
- Mở khóa trọn cuốn: 39.000đ mua một lần, mã sản phẩm Google Play `sach_con_trung_full_39k`.
- Bản trong repo hiện là bản kiểm tra (`TEST_UNLOCK=true`); khi phát hành đặt `TEST_UNLOCK=false`.

## Cấu trúc

- `index.html` — toàn bộ sách (WebView đọc từ assets, đường dẫn tương đối).
- `assets/` — ảnh nhân vật, ảnh viền tô màu `outline-*.png`, bìa `bia-sach.jpg`, nhạc `nhac-*.mp3`, `assets/voice/` (324 clip giọng), `assets/sound/` (14 tiếng kêu).
- `app-icon-512.png` — icon 512×512.
- `prompt-aistudio.txt` — prompt đóng gói Android bằng Aistudio.
