# Công Cụ Kỹ Thuật & Quy Trình Sử Dụng AI

Bạn không chỉ sử dụng AI để hỏi đáp mà đang từng bước tích hợp AI như một công cụ hỗ trợ phát triển sản phẩm thực tế.

---

## 1. Bốn công cụ cốt lõi trong quy trình

1. **Antigravity – AI Development Agent**  
   Dùng để chỉnh sửa code, kiểm tra dự án, hỗ trợ KiCad và thực hiện các tác vụ nhiều bước.
2. **ChatGPT – Technical Assistant**  
   Dùng để phân tích, giải thích, kiểm tra quyết định kỹ thuật, viết prompt và học kiến thức.
3. **KiCad – Engineering Tool**  
   Dùng để thiết kế schematic, PCB, kiểm tra kết nối (ERC/DRC) và hoàn thiện phần cứng.
4. **GitHub – Project Management & Portfolio**  
   Dùng để quản lý source code, lưu lịch sử thay đổi và trình bày sản phẩm.

---

## 2. Quy tắc làm việc với AI (Human-in-the-loop)

### Điều không mong muốn từ AI

- Tự ý thay đổi thiết kế đã chốt.
- Sửa quá nhiều file không liên quan đến phạm vi yêu cầu.
- Dùng những công cụ đã yêu cầu không sử dụng (ví dụ: Swarm).
- Chỉ báo cáo hoàn thành mà không đưa ra bằng chứng kiểm tra.
- Làm tất cả mà không giải thích.

### Quy trình mong muốn từ AI

1. Đọc và hiểu dự án trước.
2. Xác định rõ phạm vi thay đổi.
3. Thực hiện đúng yêu cầu.
4. Báo cáo các file đã sửa.
5. Giải thích lý do kỹ thuật.
6. Đưa ra kết quả kiểm thử.
7. Chờ review trước khi commit/push nếu đó là quy trình đã thống nhất.

> **Nhận xét:** Bạn sử dụng AI theo mô hình **Human-in-the-loop** — AI thực hiện và đề xuất, con người kiểm tra và ra quyết định cuối cùng.
