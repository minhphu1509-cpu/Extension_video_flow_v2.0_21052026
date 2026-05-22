# Tài liệu Kỹ thuật: Chrome Extension DMP.VIDEO.FLOW

Chào sếp Phú, đây là tài liệu chi tiết để xây dựng tiện ích mở rộng hỗ trợ tạo kịch bản video trên Google Flow.

---

## 1. Mục tiêu Dự án
Xây dựng một công cụ hỗ trợ (Extension) cho nền tảng Google Flow nhằm:
* Tự động hóa việc tạo prompt kịch bản video.
* Quản lý hình ảnh nguồn để tạo các đoạn clip ngắn 8 giây.
* Phân loại công cụ theo các lĩnh vực: Bất động sản, Kiến trúc, Timelapse, và Xây dựng.

## 2. Cấu trúc Tính năng (Tabbed Interface)
Tiện ích bao gồm 4 tab chính:
1.  **Video Bất động sản:** Tập trung vào flycam, bối cảnh tổng thể và hạ tầng.
2.  **Video Kiến trúc:** Nhấn mạnh vào vật liệu (concrete, wood), ánh sáng tropical và biophilic design.
3.  **Video Timelapse:** Kịch bản thay đổi ánh sáng từ ngày sang đêm hoặc theo mùa.
4.  **Video Quá trình xây dựng:** Mô phỏng các giai đoạn từ phần móng đến hoàn thiện.

## 3. Quy trình Xử lý Ảnh & Prompt
* **Upload:** Cho phép chọn nhiều ảnh từ máy tính.
* **Logic:** Mỗi ảnh tải lên sẽ tự động được gán tham số tạo clip dài 8 giây.
* **Prompt Automation:** Người dùng chọn các option (góc quay, tâm trạng, vật liệu) và Extension sẽ tự động ghép thành một prompt chuyên nghiệp.
* **Integration:** Nút "Gửi sang Flow" sẽ tự động điền prompt và tải ảnh lên các trường tương ứng trên trang web Google Flow.

## 4. Cấu trúc Mã nguồn (Tham khảo)
* `manifest.json`: Khai báo quyền `storage`, `activeTab` và `scripting`.
* `popup.html`: Giao diện hiện đại, tối giản.
* `content.js`: Script để inject và điền dữ liệu vào DOM của Google Flow.

---

**Người soạn:** Nhóc thông minh
**Dành cho:** Sếp Phú
