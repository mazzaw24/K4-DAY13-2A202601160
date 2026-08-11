# Phân công vai trò & Nhiệm vụ nhóm 4 người

Dựa trên yêu cầu và tài liệu của Lab 13 (Observability cho hệ thống AI), dưới đây là chi tiết phân chia công việc và các file cần thao tác cho từng thành viên.

## 🧑‍💻 Thành viên A: Logging & Middleware
**Nhiệm vụ:** Phụ trách CP1 (Xử lý Middleware, cấu hình Correlation ID, và gán log metadata).
**Các file cần làm việc chính:**
- [app/middleware.py](file:///c:/Users/daohi/OneDrive/Máy tính/lab 13/K4-DAY13-2A202601160/app/middleware.py): Giải quyết các `TODO` liên quan đến việc sinh và gán `x-request-id` (Correlation ID), gắn ID vào structlog contextvars, clear context tránh rò rỉ, và trả về Header.
- [app/main.py](file:///c:/Users/daohi/OneDrive/Máy tính/lab 13/K4-DAY13-2A202601160/app/main.py): Hoàn thành `TODO` phần "Enrich logs with request context" (gắn thêm các metadata như `user_id_hash`, `session_id`, `feature`, `model`, `env`).

---

## 🕵️‍♂️ Thành viên B: Security & Compliance
**Nhiệm vụ:** Phụ trách CP1 (Uncomment processor, cấu hình regex patterns để che PII và nâng cấp che PII toàn cục).
**Các file cần làm việc chính:**
- [app/pii.py](file:///c:/Users/daohi/OneDrive/Máy tính/lab 13/K4-DAY13-2A202601160/app/pii.py): Bổ sung thêm các Regex patterns (như hộ chiếu, email, địa chỉ...) vào `TODO: Add more patterns` để làm sạch dữ liệu.
- [app/logging_config.py](file:///c:/Users/daohi/OneDrive/Máy tính/lab 13/K4-DAY13-2A202601160/app/logging_config.py): Tìm khối `TODO: Register your PII scrubbing processor here` để kích hoạt bộ xử lý PII trước khi xuất log ra ngoài.

---

## 📈 Thành viên C: Metrics & Alerting
**Nhiệm vụ:** Phụ trách CP2 (Tích hợp Langfuse để lấy traces, đo đếm `error_rate_pct`, viết SLO, Alert rules và Runbook).
**Các file cần làm việc chính:**
- [app/tracing.py](file:///c:/Users/daohi/OneDrive/Máy tính/lab 13/K4-DAY13-2A202601160/app/tracing.py) và [app/prompt_management.py](file:///c:/Users/daohi/OneDrive/Máy tính/lab 13/K4-DAY13-2A202601160/app/prompt_management.py): Đảm bảo việc trace bằng Langfuse thu thập đủ dữ liệu. Quản lý việc versioning prompt (v1, v2) theo `docs/PROMPT_VERSIONING.md`.
- [config/alert_rules.yaml](file:///c:/Users/daohi/OneDrive/Máy tính/lab 13/K4-DAY13-2A202601160/config/alert_rules.yaml): Hoàn thiện các cảnh báo `TODO` (như đặt threshold cho error, high latency, missing correlation ID,...).
- [config/slo.yaml](file:///c:/Users/daohi/OneDrive/Máy tính/lab 13/K4-DAY13-2A202601160/config/slo.yaml): Viết/Cập nhật các mục tiêu SLO như `error_rate_pct`, `latency_p95_ms`.
- **Runbook:** Cần tự viết hoặc ghi chú các kịch bản xử lý khi Alert bắn ra (có thể ghi trong REPORT.md hoặc thêm một file tài liệu).

---

## 🚨 Thành viên D: QA & Incident Analyst
**Nhiệm vụ:** Chạy load test sinh dữ liệu, thiết kế Dashboard Spec, chủ trì điều tra Challenge (CP3) và tổng hợp báo cáo.
**Các file cần làm việc chính:**
- [config/dashboard.yaml](file:///c:/Users/daohi/OneDrive/Máy tính/lab 13/K4-DAY13-2A202601160/config/dashboard.yaml): Cấu hình đủ 6 panel theo spec chuẩn từ file log (`data/logs.jsonl`), dựa trên `docs/DASHBOARD_SETUP.md`.
- **Scripts điều tra:** Chạy lệnh `python scripts/load_test.py` để sinh traffic và `python scripts/inject_incident.py` để mở khóa challenge. 
- [submission/REPORT.md](file:///c:/Users/daohi/OneDrive/Máy tính/lab 13/K4-DAY13-2A202601160/submission/REPORT.md): Là file đích để D ghi lại root cause, evidence (Trace ID, logs cụ thể), cách fix lỗi của CP3 và chuẩn bị Demo cuối giờ.
- **Thư mục evidence:** Quản lý ảnh chụp và tài liệu tải lên thư mục `submission/evidence/`.
