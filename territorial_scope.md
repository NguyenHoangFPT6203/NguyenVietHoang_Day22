# Territorial Scope — VinBot
**Date:** 08/05/2026

## Câu hỏi 1: User EU?
- **Có user EU hiện tại:** 0.
- **Kế hoạch mở rộng EU 12 tháng:** YES. VinFast đã bàn giao xe VF8/VF9 tại Đức, Pháp. VinBot dự kiến hỗ trợ mảng xe máy điện (EV Scooter) tại thị trường Ý và Hà Lan vào Q4/2026.
- **Kết luận:** EU AI Act áp dụng = **YES**. 
  - Cần chỉ định **Đại diện pháp lý tại EU** (EU Legal Representative) trước tháng 08/2026.
  - Phải audit tính năng "Chẩn đoán lỗi" vì có thể bị xếp vào nhóm "High-risk AI" theo EU AI Act (liên quan đến an toàn giao thông).

## Câu hỏi 2: Dữ liệu Việt Nam?
### 5 loại dữ liệu cá nhân (PII) đang xử lý thực tế:
1. **Thông tin định danh:** Họ tên khách hàng (U_VIN_001), Số điện thoại (để gửi OTP/SMS xác nhận).
2. **Thông tin phương tiện:** Mã số VIN (17 ký tự), Biển số xe, Lịch sử sửa chữa tại xưởng.
3. **Thông tin Telemetry:** ODO (số km), SOH (sức khỏe pin), Tọa độ GPS cuối cùng của xe (để tìm xưởng gần nhất).
4. **Thông tin hội thoại:** Transcript chat chứa các thắc mắc về bảo hành và khiếu nại.
5. **Thông tin kỹ thuật thiết bị:** Địa chỉ IP, Browser Fingerprint của người dùng khi chat.

### Luồng dữ liệu chuyển ra nước ngoài (Cross-border Transfer):
- **Vendor 1:** OpenAI (San Francisco, Mỹ) — Nhận Transcript chat + Metadata để xử lý NLP.
- **Vendor 2:** Helicone.ai (Mỹ) — Lưu trữ toàn bộ Audit Log, Prompt, và Response để giám sát chất lượng.
- **Vendor 3:** Vercel/AWS (Singapore/Mỹ) — Hosting backend và frontend.

### Kết luận: PDPL áp dụng = **YES** + CTIA = **BẮT BUỘC**.
- Theo Nghị định 13/2023 và Luật BVDLCN mới, VinBot phải lập hồ sơ Đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài và nộp cho **Cục An ninh mạng (A05) - Bộ Công an**.

## Câu hỏi 3: Tầng rủi ro Luật AI VN?
- **Phân loại:** **Tầng Trung Bình** (AI tạo nội dung & Chatbot).
- **Lập luận:** VinBot tương tác trực tiếp với người tiêu dùng, cung cấp thông tin có tính chất tư vấn chính sách/bảo hành. Có nguy cơ gây nhầm lẫn hoặc thiệt hại tài chính nếu AI đưa thông tin sai.
- **Nghĩa vụ tương ứng:**
  - Dán nhãn "Nội dung do AI cung cấp" rõ ràng trên giao diện chat.
  - Đăng ký hồ sơ với **Bộ Khoa học và Công nghệ (Cổng AI Quốc gia)**.
  - Lưu trữ nhật ký hội thoại (Log) tối thiểu 2 năm để phục vụ thanh tra.

## 4 deadlines thực tế cho Founder (Notion Calendar)
- [ ] **15/05/2026:** Hoàn tất bản thảo **CTIA** (Chuyển dữ liệu ra nước ngoài) để nộp A05.
- [ ] **01/06/2026:** Cập nhật **Privacy Policy** trên Website, thêm Checkbox "Đồng ý xử lý dữ liệu qua AI" trước khi user bắt đầu chat.
- [ ] **02/08/2026:** Deadline tuân thủ **EU AI Act** cho các tính năng chẩn đoán lỗi xe (High-risk).
- [ ] **15/10/2026:** Nộp hồ sơ đăng ký hệ thống AI lên Bộ KH&CN (Trước khi hết hạn ân hạn 12 tháng của Luật AI VN).
