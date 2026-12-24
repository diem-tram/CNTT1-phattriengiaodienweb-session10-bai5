# Trả lời bài N3 — Cửa hàng đĩa than Vòng Quay

- **Bề rộng ô nhập (390 px):** 227.5 px (vùng nội dung 209.9 px, `input#tu-khoa`)
- **Bề rộng ô nhập (1280 px):** 1117.1 px (vùng nội dung 1099.5 px, `input#tu-khoa`)
- **Đối chiếu biểu mẫu (`.search-form`):** Ở cả 390 px (358.4 × 62.4 px) và 1280 px (1248 × 62.4 px), mép phải của nút "Tìm" trùng với mép phải vùng nội dung biểu mẫu, không còn khoảng trống thừa ở cuối dòng.
- **Kiểm tra bố cục & trình duyệt:**
  - `python kiem_tra.py`: 33/33 mục đạt
  - Trang không cuộn ngang ở 390 px, không phần tử nào tràn mép phải
  - `Computed` xác nhận `display`, `flex-grow` và `Rendered Fonts` đúng phông web tiếng Việt
- **Trình xác thực:** W3C HTML Validator (0 lỗi; giữ nguyên `starter/index.html` )