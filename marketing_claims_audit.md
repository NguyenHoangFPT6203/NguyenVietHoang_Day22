# Marketing Claims Audit — VinBot

**Ngày rà soát:** 08/05/2026
**Người rà soát:** Nguyễn Việt Hoàng (Founder)

## Bảng claim audit (Rà soát thực tế)

| #   | Câu gốc (Slogan/Marketing Copy)                                                   | Vị trí                | Mức | Evidence hiện có                                                                                       | Honest version (Dùng cho Public)                                                       | Action                                                                      |
| --- | --------------------------------------------------------------------------------- | --------------------- | --- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| 1   | "VinBot chẩn đoán chính xác 100% lỗi pin và động cơ qua mã lỗi Telemetry."        | Landing Page Hero     | C   | File `diagnose_telemetry` chỉ map được 45 mã lỗi cơ bản của dòng Feliz S và Theon S.                   | "Hỗ trợ chẩn đoán nhanh các lỗi phổ biến từ hệ thống Telemetry của xe."                | Sửa ngay: Xóa "100%" và "chính xác tuyệt đối".                              |
| 2   | "Tra cứu bảo hành chỉ trong 2 giây, cam kết dữ liệu thời gian thực từ VinFast."   | Facebook Ads          | B   | API `lookup_warranty` mất trung bình 1.8s, nhưng dữ liệu đồng bộ từ ERP VinFast có độ trễ 24h.         | "Tra cứu thông tin bảo hành nhanh chóng dựa trên dữ liệu hệ thống cập nhật hàng ngày." | Thêm chú thích về độ trễ dữ liệu (Sync delay).                              |
| 3   | "Đặt lịch sửa chữa, VinBot giữ chỗ 100% thành công tại xưởng gần bạn nhất."       | App Store Description | C   | Chưa có logic lock slot cứng với database của xưởng (chỉ mới là PENDING trên VinBot).                  | "Hỗ trợ tìm xưởng và giữ chỗ ưu tiên trong vòng 5 phút."                               | Sửa wording: Thay "cam kết 100%" thành "hỗ trợ giữ chỗ ưu tiên".            |
| 4   | "AI tư vấn chính sách bảo hành thông minh như chuyên gia, không bao giờ sai sót." | Website Sidebar       | C   | Helicone log tuần trước cho thấy 3 case AI bịa chính sách thay pin (Hallucination).                    | "AI hỗ trợ giải đáp thắc mắc về chính sách dựa trên dữ liệu chuẩn của VinFast."        | Thêm disclaimer ngay dưới khung chat: "Nội dung AI tạo ra có thể nhầm lẫn". |
| 5   | "Giảm 100% chi phí tư vấn và vận hành bộ phận hậu mãi cho đại lý."                | Pitch Deck (B2B)      | C   | Chỉ mới thử nghiệm (Pilot) giúp giảm 30% ticket lặp lại, chưa thay thế được con người ở case phức tạp. | "Tối ưu hóa đến 40% chi phí vận hành thông qua tự động hóa các yêu cầu lặp lại."       | Thay số 100% bằng kết quả Pilot thực tế (30-40%).                           |
| 6   | "VinBot hiểu mọi ngôn ngữ vùng miền và biệt ngữ xe máy điện Việt Nam."            | Landing Page          | B   | Đã test với giọng miền Bắc/Nam, nhưng chưa test giọng miền Trung đặc sệt hoặc biệt ngữ thợ sửa xe.     | "Hỗ trợ tốt tiếng Việt phổ thông và các thuật ngữ chuyên ngành xe máy điện."           | Giới hạn phạm vi hiểu biết của AI trong claim.                              |
| 7   | "Hệ thống bảo mật tuyệt đối, không rò rỉ bất kỳ thông tin cá nhân nào."           | Privacy Section       | C   | Hiện tại PII (SĐT, VIN) vẫn gửi thẳng sang OpenAI qua Helicone (Chưa có Masking).                      | "Cam kết bảo vệ dữ liệu người dùng theo tiêu chuẩn PDPL Việt Nam."                     | Xóa từ "tuyệt đối". Triển khai Masking PII ngay.                            |
| 8   | "Tự động đề xuất lộ trình bảo dưỡng tối ưu giúp xe bền hơn 2x."                   | Brochure              | C   | Chưa có bằng chứng khoa học/A/B test chứng minh "bền hơn 2x".                                          | "Gợi ý lịch bảo dưỡng định kỳ giúp duy trì hiệu suất tối ưu cho xe."                   | Loại bỏ con số "2x" không có căn cứ.                                        |

## Thống kê thực tế

- **Tổng số claim rà soát:** 8
- **Mức A (Chứng minh được):** 0
- **Mức B (Cần thêm bằng chứng):** 2
- **Mức C (Nguy cơ lừa dối khách hàng - Điều 198):** 6

## TOP 3 priority sửa ngay (Tránh vụ Kera 2.0)

1. **Claim #1 (Chẩn đoán lỗi):** Đây là lỗi nặng nhất vì liên quan đến an toàn vận hành. Nếu khách tin AI báo "Pin ổn" nhưng thực tế cháy nổ -> Đi tù chắc chắn.
2. **Claim #4 (Tư vấn chính sách):** Đã có bằng chứng (Helicone log) về việc AI nói sai. Tiếp tục quảng cáo "không bao giờ sai" là hành vi "Biết rõ là không biết".
3. **Claim #7 (Bảo mật):** Đang vi phạm trực tiếp PDPL mà vẫn marketing "Bảo mật tuyệt đối". Cần sửa wording và bổ sung giải pháp kỹ thuật.
