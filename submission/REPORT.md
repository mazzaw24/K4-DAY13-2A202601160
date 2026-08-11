# Báo cáo Day 13 Observability

## 1. Thông tin nhóm

- Tên nhóm: Nhóm 2A - Day 13
- Repository URL:
- Commit SHA cuối:
- Thành viên và vai trò:
  - **Đào Trung Hiếu** (Thành viên A - Logging & Middleware): Phụ trách CP1 (Xử lý Middleware, cấu hình Correlation ID, gán log metadata trong `app/middleware.py`, `app/main.py`).
  - **Phan Văn Hoàng Nam** (Thành viên B - Security & Compliance): Phụ trách CP1 (Uncomment processor, cấu hình regex patterns che PII trong `app/pii.py`, `app/logging_config.py`).
  - **Phạm Thế Đăng** (Thành viên C - Metrics & Alerting): Phụ trách CP2 (Tích hợp Langfuse traces, prompt versioning, cấu hình `config/alert_rules.yaml`, `config/slo.yaml` và Runbook).
  - **Trần Đăng Nguyên** (Thành viên D - QA & Incident Analyst): Phụ trách CP3 (Cấu hình `config/dashboard.yaml`, chạy load test, điều tra Challenge, tổng hợp `submission/REPORT.md` và quản lý evidence).

## 2. Kết quả kỹ thuật

- Điểm `validate_logs.py`:
- Tổng số traces:
- Số PII leak còn lại:
- Link/đường dẫn dashboard:

## 3. Logging và tracing

- Evidence correlation ID:
- Evidence PII redaction:
- Evidence trace waterfall:
- Giải thích một span đáng chú ý:

## 4. Prompt versioning

- Prompt name:
- Version/label baseline:
- Version/label candidate:
- Trace ID của mỗi version:
- Bằng chứng đổi label hoặc rollback:

## 5. Dashboard, SLO và alerts

- Kết quả `validate_dashboard.py`:
- Evidence dashboard:
- SLO đã chọn và lý do:
- Alert rules và runbook:

## 6. Điều tra challenge

- Challenge ID:
- Triệu chứng từ metrics:
- Trace ID liên quan:
- Log line/correlation ID liên quan:
- Root cause:
- Fix action:
- Preventive measure:

## 7. Đóng góp cá nhân

Với mỗi thành viên, ghi rõ nhiệm vụ và link commit/PR tương ứng.

| Thành viên | Phần việc | Commit/PR | Điều đã học |
|---|---|---|---|
| **Đào Trung Hiếu** | **Thành viên A: Logging & Middleware**<br>- Cấu hình `x-request-id` (Correlation ID) trong `app/middleware.py`<br>- Gán log metadata (`user_id_hash`, `session_id`, `feature`, `model`, `env`) trong `app/main.py` | Main / Commit CP1 | Quản lý request contextvars, cấu hình middleware FastAPI và structlog logging. |
| **Phan Văn Hoàng Nam** | **Thành viên B: Security & Compliance**<br>- Bổ sung Regex patterns che PII (Passport, Email, Addr...) trong `app/pii.py`<br>- Register PII scrubbing processor trong `app/logging_config.py` | Main / Commit CP1 | Thiết kế PII redaction processor, regex pattern matching để bảo vệ dữ liệu nhạy cảm. |
| **Phạm Thế Đăng** | **Thành viên C: Metrics & Alerting**<br>- Langfuse tracing trong `app/tracing.py`<br>- Quản lý Prompt versioning (`app/prompt_management.py`) & Viết SLO (`config/slo.yaml`), Alert rules (`config/alert_rules.yaml`), Runbook | Main / Commit CP2 | Tích hợp Langfuse SDK, theo dõi Prompt Versioning, thiết lập ngưỡng Alerting & SLO. |
| **Trần Đăng Nguyên** | **Thành viên D: QA & Incident Analyst**<br>- Cấu hình 6 panels dashboard trong `config/dashboard.yaml`<br>- Chạy `scripts/load_test.py` & `scripts/inject_incident.py`<br>- Điều tra CP3 Challenge, viết báo cáo & tổng hợp evidence (`submission/REPORT.md`) | Main / Commit CP3 | Xây dựng Dashboard spec, phân tích log/trace để tìm root cause sự cố và tổng hợp báo cáo nhóm. |
