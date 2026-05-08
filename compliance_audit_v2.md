# AI Compliance Audit v2 — VinBot (Thực tế & Sát sườn)

**Ngày thực hiện:** 08/05/2026
**Chuyên viên thực hiện:** AI Compliance Officer (Nguyễn Việt Hoàng - Founder)

---

## DANH SÁCH VI PHẠM THỰC TẾ (Phát hiện qua Audit Log & Tech Stack)

### VI PHẠM 1: Marketing thổi phồng tính năng chẩn đoán lỗi

- **Luật áp dụng:** Bộ luật Hình sự Việt Nam
- **Điều:** Điều 198 (Tội lừa dối khách hàng)
- **Bằng chứng trong sản phẩm:** Quote từ Landing Page: _"VinBot chẩn đoán chính xác mọi hỏng hóc pin/động cơ chỉ qua 1 mã lỗi."_
- **Sự thật kỹ thuật:** File `diagnose_telemetry` chỉ hỗ trợ 45/200+ mã lỗi thực tế của VinFast. Với mã lỗi lạ, AI thường trả về "Lỗi hệ thống chung" nhưng marketing lại nói là "chính xác mọi hỏng hóc".
- **Hành động sửa:** Cập nhật Landing Page ngay: "Hỗ trợ nhận diện các nhóm lỗi phổ biến...". Founder ký biên bản rà soát claim kỹ thuật.
- **Deadline:** 12/05/2026.

### VI PHẠM 2: Dữ liệu cá nhân (PII) bị rò rỉ qua Prompt sang OpenAI

- **Luật áp dụng:** Luật Bảo vệ dữ liệu cá nhân (PDPL)
- **Điều:** Điều 8 (Vi phạm bảo vệ dữ liệu cá nhân) & Điều 30 (AI & Dữ liệu lớn)
- **Bằng chứng trong sản phẩm:** Helicone Log Request ID `#req_9988`: User chat: _"Tôi là Trần Văn A, số điện thoại 090xxxxxxx, mã VIN xe là VNFxxxx..."_. Backend gửi nguyên văn chuỗi này sang OpenAI API mà không qua bộ lọc (Masking/Redaction).
- **Nguy cơ:** Dữ liệu cá nhân nhạy cảm của khách hàng Việt Nam đang được lưu trữ tại server Mỹ mà chưa có biện pháp kỹ thuật bảo vệ (Masking).
- **Hành động sửa:** Triển khai thư viện `presidio-analyzer` hoặc regex custom để mask SĐT/VIN/Họ tên ở backend trước khi gọi OpenAI.
- **Deadline:** 15/05/2026.

### VI PHẠM 3: Cam kết sai về chính sách bảo hành (Hallucination)

- **Luật áp dụng:** Bộ luật Hình sự Việt Nam
- **Điều:** Điều 198 (Lừa dối khách hàng - "Biết rõ là không biết")
- **Bằng chứng trong sản phẩm:** Transcript ID `#chat_552`: AI trả lời khách: _"Dòng xe Feliz S của anh được bảo hành pin trọn đời miễn phí"_.
- **Sự thật:** Chính sách chỉ bảo hành 8 năm. AI đã bịa ra (hallucinate) do prompt chưa chặt chẽ và thiếu source kiểm chứng (Knowledge base lỗi).
- **Hành động sửa:** Enforce rule: AI bắt buộc phải trích dẫn ID dòng trong Policy Table (Notion) trước khi trả lời về tiền/thời gian bảo hành.
- **Deadline:** 10/05/2026.

### VI PHẠM 4: Thiếu dán nhãn AI & Cảnh báo rủi ro nội dung

- **Luật áp dụng:** Luật AI Việt Nam (134/2025/QH15)
- **Điều:** Điều 9 (Nghĩa vụ của hệ thống AI tầng Trung bình)
- **Bằng chứng trong sản phẩm:** Giao diện webchat hiện tại không có dòng chữ "Nội dung do AI tạo ra" hoặc "AI có thể nhầm lẫn". User có thể tin 100% vào các con số kỹ thuật AI đưa ra.
- **Hành động sửa:** Thêm Footer vào khung chat: _"Powered by VinBot AI. Nội dung chỉ mang tính chất tham khảo kỹ thuật, vui lòng xác nhận lại với nhân viên xưởng."_
- **Deadline:** 09/05/2026.

### VI PHẠM 5: Tiếp tục vận hành khi hệ thống booking bị tấn công (Abuse)

- **Luật áp dụng:** Bộ luật Hình sự Việt Nam
- **Điều:** Điều 324 (Tội rửa tiền - theo pattern hỗ trợ hạ tầng phạm tội)
- **Bằng chứng trong sản phẩm:** Phát hiện 1 nhóm user ảo liên tục dùng VinBot để "chiếm slot" ảo tại các xưởng Hà Nội nhằm bán lại chỗ cho khách thực tế (Black market booking). Hệ thống ghi nhận spike nhưng founder chưa tắt tính năng để hưởng metric "Booking Growth".
- **Hành động sửa:** Giới hạn 1 SĐT chỉ được giữ 1 slot PENDING. Tự động hủy slot sau 5 phút nếu không có OTP xác nhận.
- **Deadline:** 15/05/2026.

---

## TỔNG KẾT & ƯU TIÊN CẤP BÁCH (FOUNDER'S FOCUS)

1. **ƯU TIÊN 1 (Tránh án hình sự):** Sửa ngay các Marketing Claims về an toàn xe (Vi phạm 1) và Cam kết tài chính (Vi phạm 3). Đây là vùng "Kill Zone" của Điều 198.
2. **ƯU TIÊN 2 (Tuân thủ PDPL):** Triển khai Masking PII (Vi phạm 2) để bảo vệ data khách hàng trước khi A05 vào cuộc kiểm tra định kỳ tháng 6.
3. **ƯU TIÊN 3 (Vận hành an toàn):** Triển khai OTP cho booking (Vi phạm 5) để dẹp nạn "slot ảo", bảo vệ uy tín với các xưởng dịch vụ đối tác.
