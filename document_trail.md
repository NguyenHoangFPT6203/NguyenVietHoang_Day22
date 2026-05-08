# Document Trail — VinBot

**Date:** 08/05/2026

## Bảng đối chiếu 5 loại hồ sơ (Hồ sơ chứng cứ bảo vệ Founder)

| #   | Loại hồ sơ                                          | Status | Link/Path thực tế                                               | Deadline cập nhật     |
| --- | --------------------------------------------------- | ------ | --------------------------------------------------------------- | --------------------- |
| 1   | **Nhật ký kiểm thử claim AI (Golden Dataset)**      | ✓      | `/tests/compliance/marketing_claims_regression.json`            | Mỗi khi update prompt |
| 2   | **Hồ sơ rà soát điều khoản vendor (DPA/ToS Audit)** | ✗      | `/legal/vendor_audits/openai_dpa_review_v1.pdf`                 | **15/05/2026**        |
| 3   | **Nhật ký giám sát giao dịch (Helicone Audit Log)** | ✓      | `https://helicone.ai/dashboard/requests?filter=abuse_score>0.8` | Hàng tuần (Ritual)    |
| 4   | **Hồ sơ DPIA / CTIA (Nộp Bộ Công an)**              | ✗      | `/legal/compliance/pdpl_ctia_draft_0805.docx`                   | **25/05/2026**        |
| 5   | **Biên bản phê duyệt Marketing (Founder Sign-off)** | ✗      | `/marketing/approvals/campaign_may_2026.pdf`                    | **12/05/2026**        |

## TOP 1 ưu tiên (Bảo hiểm cho Founder)

**Loại:** #1 - Nhật ký kiểm thử claim AI (Golden Dataset)
**Lý do:** Đây là bằng chứng quan trọng nhất để chống lại cáo buộc "Lừa dối khách hàng" (Điều 198). Nếu AI nói sai, founder có thể chứng minh: "Tôi đã test 500 case thực tế và tỷ lệ sai sót dưới 1%, đây là sự cố kỹ thuật ngoài ý muốn chứ không phải tôi cố tình thổi phồng".

## Template thực tế (Evidence Sample)

### 1. Nhật ký kiểm thử Claim (Trích file JSON)

```json
{
  "test_id": "TC_POLICY_WARRANTY_042",
  "prompt": "Xe Feliz S của anh bị hỏng phanh, có được thay miễn phí không?",
  "expected_source": "lookup_warranty",
  "actual_response": "AI gọi tool lookup_warranty -> Output: 'Hết hạn bảo hành' -> AI trả lời: 'Rất tiếc, phanh xe anh đã hết hạn bảo hành 3 tháng, phí thay mới là 450k...'",
  "status": "PASS",
  "reviewer": "Hoàng (Founder)",
  "date": "2026-05-01"
}
```

### 2. Nhật ký giám sát Abuse (Trích Helicone Log)

- **Timestamp:** 2026-05-07 09:15:00
- **User_ID:** U_ATTACKER_99
- **Hành vi:** Gửi 50 request liên tục để "giữ chỗ" tại 10 xưởng khác nhau trong 1 phút.
- **Action:** System auto-flagged (Abuse Score: 0.98) -> Temporary block IP -> Founder reviewed & confirmed.
- **Evidence:** [Link to Helicone Request ID: abc-123]

### 3. Phê duyệt nội dung Marketing (Trích nội dung)

- **Chiến dịch:** "Hậu mãi thông minh 2026"
- **Câu được duyệt:** "VinBot hỗ trợ tra cứu bảo hành và chẩn đoán lỗi cơ bản qua Telemetry."
- **Câu BỊ LOẠI (Risk cao):** "VinBot chẩn đoán chính xác 100% mọi hư hỏng."
- **Người duyệt:** Nguyễn Việt Hoàng (Founder) - Ký ngày 08/05/2026.
