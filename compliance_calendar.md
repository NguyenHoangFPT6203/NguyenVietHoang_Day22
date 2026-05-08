# Compliance Calendar — VinBot (Thực tế & Chi tiết)

Lịch trình tuân thủ này được thiết kế để bảo vệ Founder và Team trước các mốc thanh tra thực tế tại Việt Nam.

## 4 Cột mốc Deadline Pháp lý (Priority)

| Ngày | Cột mốc | Luật áp dụng | Trạng thái | Hành động bắt buộc |
|------|---------|--------------|------------|----------------------|
| **01/01/2026** | PDPL hiệu lực | Luật BVDLCN VN | **Quá hạn** | Rà soát luồng data PII, cập nhật Privacy Policy (Consent). |
| **01/03/2026** | Luật AI VN hiệu lực | Luật AI VN | **Quá hạn** | Dán nhãn AI (Labeling), chuẩn bị hồ sơ đăng ký Bộ KH&CN. |
| **02/08/2026** | EU AI Act (High-risk) | EU AI Act | Sắp tới (3 tháng) | Chỉ định đại diện EU, audit tính năng an toàn chẩn đoán lỗi. |
| **01/03/2027** | Hết hạn ân hạn | Luật AI VN | Tương lai (10 tháng) | Hoàn tất đăng ký CSDL AI quốc gia (Nghĩa vụ đầy đủ). |

## Checklist hành động 30 ngày (Dành cho Founder)

### Tuần 1: Khắc phục "Kill Zone" (Tránh Điều 198)
- [ ] **Thứ 2:** Gửi email cho team Marketing yêu cầu hạ gỡ toàn bộ claim "100%" và "chính xác tuyệt đối" trên Landing Page.
- [ ] **Thứ 4:** Cập nhật file prompt `system_instruction.txt`: Bắt buộc AI thêm disclaimer vào cuối câu trả lời về chính sách/bảo hành.
- [ ] **Thứ 6:** Founder ký tên đóng dấu vào bản in [marketing_claims_audit.md](file:///c:/Users/DELL/OneDrive/Desktop/VinAI/Ass_day22/assignments/NguyenVietHoang_Day22/marketing_claims_audit.md) để làm hồ sơ chứng cứ.

### Tuần 2: Kỹ thuật & Bảo mật (Tuân thủ PDPL)
- [ ] **Task 1:** Deploy module Masking PII lên Production (Dùng regex lọc SĐT/VIN/Biển số trước khi call API).
- [ ] **Task 2:** Chỉnh sửa giao diện Webchat: Thêm Checkbox *"Tôi đồng ý xử lý dữ liệu qua AI theo chính sách bảo mật"* trước khi cho phép user chat.
- [ ] **Task 3:** Setup Alert trên Helicone: Nếu Abuse Score > 0.8 gửi ngay về Slack #incidents.

### Tu tuần 3: Hồ sơ giấy tờ (Hành chính)
- [ ] **Task 1:** Thuê công ty luật soạn thảo bộ hồ sơ **CTIA** (Đánh giá tác động chuyển dữ liệu ra nước ngoài) nộp A05.
- [ ] **Task 2:** Soạn thảo DPA (Data Processing Agreement) gửi cho OpenAI/Helicone yêu cầu cam kết bảo mật data người dùng Việt Nam.
- [ ] **Task 3:** Tạo folder `/legal/compliance` trên OneDrive công ty, lưu trữ toàn bộ transcript review hàng tuần.

### Tuần 4: Audit & Đào tạo nội bộ
- [ ] **Ritual:** Tổ chức buổi training 15 phút cho team về "Rủi ro lừa dối khách hàng" (Kera pattern).
- [ ] **Audit:** Chạy lại Lab 4 (Compliance Audit v2) để kiểm tra các lỗ hổng đã được vá.
- [ ] **Review:** Founder duyệt bản thảo báo cáo tuân thủ gửi nhà đầu tư (Raise quality signal).

---
*Lưu ý: Nếu có bất kỳ thay đổi nào về luồng dữ liệu hoặc model AI, lịch trình này phải được rà soát lại ngay lập tức.*
