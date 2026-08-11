# Template Alert và Runbook

Mỗi alert phải dựa trên triệu chứng người dùng hoặc SLO, không dựa trực tiếp vào tên implementation nội bộ.

## Alert 1

- Tên: high_latency_p95
- Severity: warning
- SLI/SLO liên quan: latency_p95_ms <= 3000ms (SLO target: 99.5%)
- Điều kiện và thời gian duy trì: "latency_p95 > 3000ms for 5 minutes"
- Ảnh hưởng tới người dùng: Người dùng phản hồi hệ thống phản hồi rất chậm, suy giảm trải nghiệm sử dụng.
- Ba bước kiểm tra đầu tiên:
  1. Kiểm tra Langfuse traces để xác định độ trễ chính phát sinh từ bước nào (RAG/retrieve hay LLM/generate).
  2. Kiểm tra log hệ thống xem có lỗi kết nối hoặc timeout ngoại vi.
  3. Kiểm tra CPU/Memory của server.
- Mitigation tạm thời: Chuyển hướng traffic sang endpoint backup hoặc tăng số lượng instance.
- Owner: on-call-engineer

## Alert 2

- Tên: elevated_error_rate
- Severity: critical
- SLI/SLO liên quan: error_rate_pct <= 2% (SLO target: 99.0%)
- Điều kiện và thời gian duy trì: "error_rate_pct > 5 for 3 minutes"
- Ảnh hưởng tới người dùng: Người dùng nhận thông báo lỗi hệ thống, không thể chat được.
- Ba bước kiểm tra đầu tiên:
  1. Lọc log `event == "request_failed"` trong `data/logs.jsonl` để lấy `error_type` và trace_id.
  2. Truy vết trace ID trên Langfuse để xác định lỗi do RAG store hay LLM API.
  3. Kiểm tra xem các bên API thứ 3 có bị downtime không.
- Mitigation tạm thời: Bật cơ chế local fallback (trả lời bằng câu trả lời mặc định không qua RAG/LLM) để đảm bảo tính khả dụng của hệ thống.
- Owner: on-call-engineer

## Alert 3

- Tên: cost_budget_exceeded
- Severity: warning
- SLI/SLO liên quan: daily_cost_usd <= 2.5 (SLO target: 100.0%)
- Điều kiện và thời gian duy trì: "daily_cost_usd > 2.5"
- Ảnh hưởng tới người dùng: Không ảnh hưởng trực tiếp đến người dùng nhưng gây vượt ngân sách hoạt động của dự án.
- Ba bước kiểm tra đầu tiên:
  1. Thống kê lượng token input/output trung bình từ metrics/dashboard.
  2. Lọc log để tìm các request có token tiêu tốn bất thường (user lạm dụng hệ thống).
  3. Kiểm tra xem có dấu hiệu tấn công DDoS/Spam request không.
- Mitigation tạm thời: Thiết lập giới hạn tối đa (Rate Limit) cho mỗi user/session, hoặc hạ cấp model LLM sang phiên bản rẻ hơn.
- Owner: team-lead
