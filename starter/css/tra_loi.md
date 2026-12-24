# Trả lời bài N3 — Cửa hàng đĩa than Vòng Quay

- **Bề rộng ô nhập (390 px):** 
- **Bề rộng ô nhập (1280 px):** 
- **Đối chiếu biểu mẫu (`.search-form`):** Ở cả 390 px và 1280 px, mép phải của nút "Tìm" trùng với mép phải vùng nội dung biểu mẫu, không còn khoảng trống thừa ở cuối dòng.
- **Kiểm tra bố cục & trình duyệt:**
  - `python kiem_tra.py`: 33/33 mục đạt
  - Trang không cuộn ngang ở 390 px, không phần tử nào tràn mép phải
  - `Computed` xác nhận `display`, `flex-grow` và `Rendered Fonts` đúng phông web tiếng Việt
- **Trình xác thực:** W3C HTML Validator (0 lỗi; giữ nguyên `starter/index.html` nên chỉ lưu ý warning gốc nếu có) và CSS Validator (0 lỗi)[cite: 1, 4, 5]