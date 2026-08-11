# Báo cáo Day 13 Observability

## 1. Thông tin nhóm

- Tên nhóm: Nhóm 2A - Day 13
- Repository URL: `https://github.com/mazzaw24/K4-DAY13-2A202601160`
- Commit SHA cuối: `371b17a49f9a8dc5a713fa6cf48d420e6cee979c`
- Thành viên và vai trò:
  - **Đào Trung Hiếu** (Thành viên A - Logging & Middleware): Phụ trách CP1 (Xử lý Middleware, cấu hình Correlation ID, gán log metadata trong `app/middleware.py`, `app/main.py`).
  - **Phan Văn Hoàng Nam** (Thành viên B - Security & Compliance): Phụ trách CP1 (Uncomment processor, cấu hình regex patterns che PII trong `app/pii.py`, `app/logging_config.py`).
  - **Phạm Thế Đăng** (Thành viên C - Metrics & Alerting): Phụ trách CP2 (Tích hợp Langfuse traces, prompt versioning, cấu hình `config/alert_rules.yaml`, `config/slo.yaml` và Runbook).
  - **Trần Đăng Nguyên** (Thành viên D - QA & Incident Analyst): Phụ trách CP3 (Cấu hình `config/dashboard.yaml`, chạy load test, điều tra Challenge, tổng hợp `submission/REPORT.md` và quản lý evidence).

## 2. Kết quả kỹ thuật

- Điểm `validate_logs.py`: 100/100
- Tổng số traces: 10
- Số PII leak còn lại: 0
- Link/đường dẫn dashboard: `config/dashboard.yaml`

## 3. Logging và tracing

- Evidence correlation ID: `submission/evidence/correlation_id_log.png`
- Evidence PII redaction: `submission/evidence/pii_redacted_log.png`
- Evidence trace waterfall: `submission/evidence/trace_waterfall.png`
- Giải thích một span đáng chú ý: Span `generate` (thuộc class `FakeLLM`) là nơi xử lý phản hồi từ mô hình ngôn ngữ lớn, chiếm khoảng 150ms độ trễ trong điều kiện bình thường. Đây là span tốn nhiều thời gian nhất của toàn bộ trace và chịu ảnh hưởng trực tiếp bởi độ dài output token sinh ra.

## 4. Prompt versioning

- Prompt name: `day13-chat`
- Version/label baseline: `baseline` (Version 1)
- Version/label candidate: `candidate` (Version 2)
- Trace ID của mỗi version:
  - Trace ID (baseline): `e195f09749eedc43ff265ad0e03a4369` (Version 1)
  - Trace ID (candidate): `24a84370f98d4c52c251af5d1ae3d194` (Version 2)
- Bằng chứng đổi label hoặc rollback: `submission/evidence/prompt_rollback.png`

## 5. Dashboard, SLO và alerts

- Kết quả `validate_dashboard.py`: HỢP LỆ (6/6 panel có trong dashboard contract)
- Evidence dashboard: `submission/evidence/dashboard.png`, `submission/evidence/dashboard_latency.png`
- SLO đã chọn và lý do:
  - **latency_p95_ms <= 3000ms (Mục tiêu 99.5% requests):** Đảm bảo phản hồi từ chatbot đủ nhanh để tối ưu hóa trải nghiệm người dùng, hạn chế tình trạng chờ đợi quá lâu gây drop-off.
  - **error_rate_pct <= 2% (Mục tiêu 99.0% requests):** Đảm bảo tính sẵn sàng và tin cậy của chatbot, cho phép tối đa 2% lỗi hệ thống (từ phía LLM API rate-limit hoặc RAG timeout).
  - **daily_cost_usd <= 2.5 (Mục tiêu 100.0% requests):** Giới hạn chi phí sử dụng LLM hàng ngày để kiểm soát ngân sách vận hành của doanh nghiệp.
  - **quality_score_avg >= 0.75 (Mục tiêu 95.0% requests):** Proxy đánh giá chất lượng câu trả lời để đảm bảo chatbot phản hồi đúng trọng tâm và tận dụng tốt tài liệu RAG.
- Alert rules và runbook:
  - Đã cấu hình 3 cảnh báo kỹ thuật chính tại [config/alert_rules.yaml].
  - Runbook xử lý chi tiết (mitigation, owner, 3 bước debug đầu tiên) đã được thiết lập đầy đủ tại [docs/alerts.md].
  - 
## 6. Điều tra challenge

- Challenge ID: day13-k4-observability-v1
- Triệu chứng từ metrics: Latency p95 tăng đột biến > 2500ms đối với các request thuộc feature `monitoring` (vượt ngưỡng SLO 2000ms).
- Trace ID liên quan: `req-124a78de` (Trace ID: `17efb15ca342a1a0f8d2cedb5c56661d`)
- Log line/correlation ID liên quan: `req-124a78de` (Event: `response_sent`, latency_ms: 2661.8ms, feature: `monitoring`)
- Root cause: Incident `rag_slow` đã kích hoạt độ trễ giả lập 2.5 giây tại bước RAG Retrieval đối với các yêu cầu có `feature: monitoring`.
- Fix action:
  1. Triển khai Caching (Redis/In-memory) cho các tài liệu RAG truy vấn thường xuyên.
  2. Tối ưu hóa Vector Search Index (HNSW/IVF) để giảm thời gian tìm kiếm context.
  3. Cấu hình Timeout threshold cho RAG Retrieval (max 1.5s) kèm chế độ Fallback trả lời không dùng RAG nếu timeout.
- Preventive measure:
  1. Cấu hình Alert Rule cảnh báo khi RAG Retrieval latency p95 > 2000ms kéo dài trên 2 phút.
  2. Áp dụng Circuit Breaker tự động ngắt RAG khi hạ tầng Vector Store gặp sự cố chậm trễ.

## 7. Đóng góp cá nhân

Với mỗi thành viên, ghi rõ nhiệm vụ và link commit/PR tương ứng.

| Thành viên | Phần việc | Commit/PR | Điều đã học |
|---|---|---|---|
| **Đào Trung Hiếu** | **Thành viên A: Logging & Middleware**<br>- Cấu hình `x-request-id` (Correlation ID) trong `app/middleware.py`<br>- Gán log metadata (`user_id_hash`, `session_id`, `feature`, `model`, `env`) trong `app/main.py` | https://github.com/mazzaw24/K4-DAY13-2A202601160/commit/2238f8d19889ab59b44a9b9c86fe62521f207215 | Quản lý request contextvars, cấu hình middleware FastAPI và structlog logging. |
| **Phan Văn Hoàng Nam** | **Thành viên B: Security & Compliance**<br>- Bổ sung Regex patterns che PII (Passport, Email, Addr...) trong `app/pii.py`<br>- Register PII scrubbing processor trong `app/logging_config.py` | https://github.com/mazzaw24/K4-DAY13-2A202601160/commit/932ae06c63702185e2116de9fd64d05070ddc900 | Thiết kế PII redaction processor, regex pattern matching để bảo vệ dữ liệu nhạy cảm. |
| **Phạm Thế Đăng** | **Thành viên C: Metrics & Alerting**<br>- Langfuse tracing trong `app/tracing.py`<br>- Quản lý Prompt versioning (`app/prompt_management.py`) & Viết SLO (`config/slo.yaml`), Alert rules (`config/alert_rules.yaml`), Runbook | https://github.com/mazzaw24/K4-DAY13-2A202601160/commit/6c779c3582c7e6bc01274b96c982ebb2f6a9d022 | Tích hợp Langfuse SDK, theo dõi Prompt Versioning, thiết lập ngưỡng Alerting & SLO. |
| **Trần Đăng Nguyên** | **Thành viên D: QA & Incident Analyst**<br>- Cấu hình 6 panels dashboard trong `config/dashboard.yaml`<br>- Chạy `scripts/load_test.py` & `scripts/inject_incident.py`<br>- Điều tra CP3 Challenge, viết báo cáo & tổng hợp evidence (`submission/REPORT.md`) | https://github.com/mazzaw24/K4-DAY13-2A202601160/commit/7759e5d780e60797f7696e3a55521ff7b2d00720 | Xây dựng Dashboard spec, phân tích log/trace để tìm root cause sự cố và tổng hợp báo cáo nhóm. |
