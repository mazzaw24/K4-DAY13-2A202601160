# Yêu cầu dashboard

Contract có thể kiểm tra bằng máy nằm tại `config/dashboard.yaml`. Hướng dẫn dựng và kiểm tra runtime nằm tại [DASHBOARD_SETUP.md](DASHBOARD_SETUP.md).

Dashboard chính cần đủ 6 nhóm thông tin:

1. Latency P50/P95/P99.
2. Traffic: request count hoặc QPS.
3. Error rate và breakdown theo loại lỗi.
4. Cost theo thời gian.
5. Tổng token input/output.
6. Quality proxy.

Tiêu chuẩn trình bày:

- Khoảng thời gian mặc định: 1 giờ.
- Tự refresh mỗi 15–30 giây nếu công cụ hỗ trợ.
- Có threshold hoặc SLO line.
- Ghi rõ đơn vị.
- Chỉ giữ 6–8 panel quan trọng ở lớp chính.
- Screenshot phải nhìn được tên panel và khoảng thời gian.

Kiểm tra contract trước khi chụp evidence:

```bash
python scripts/validate_dashboard.py
```

---

## Chi tiết đặc tả 6 nhóm chỉ số kỹ thuật (Dashboard Spec)

Dưới đây là thiết kế chi tiết cho 6 panel của Dashboard giám sát dựa trên đặc tả trong [config/dashboard.yaml](file:///d:/Lap13/K4-DAY13-2A202601160/config/dashboard.yaml):

* **Công cụ sử dụng:** Dashboard được mô tả bằng spec chuẩn định dạng YAML và hiển thị bằng giao diện trực quan hóa thông tin dựa trên dữ liệu logs từ file `data/logs.jsonl`.
* **Khoảng thời gian mặc định:** 1 giờ (60 phút).
* **Tần suất tự động làm mới (Auto Refresh):** Mỗi 30 giây.

### 1. Panel: Latency percentiles (Độ trễ)
* **Tên panel:** Latency percentiles
* **Nguồn dữ liệu:** `data/logs.jsonl` (sự kiện `response_sent`)
* **Chỉ số (Metric):** `latency_ms` (Độ trễ phản hồi của hệ thống)
* **Hàm gom nhóm (Aggregations):** P50 (Độ trễ trung vị), P95, P99
* **Đơn vị:** ms (mili-giây)
* **Ngưỡng cảnh báo (Threshold/SLO Line):** P95 `latency_ms` <= 3000 ms (Dưới 3 giây)

### 2. Panel: Request traffic (Lưu lượng truy cập)
* **Tên panel:** Request traffic
* **Nguồn dữ liệu:** `data/logs.jsonl` (sự kiện `request_received`)
* **Chỉ số (Metric):** `event`
* **Hàm gom nhóm (Aggregations):** Tổng số request (Count), Tốc độ yêu cầu mỗi phút (Rate per minute)
* **Đơn vị:** requests_per_minute (Số yêu cầu trên phút)
* **Ngưỡng cảnh báo (Threshold/SLO Line):** `rate_per_minute` >= 1 req/min (Đảm bảo có traffic tối thiểu)

### 3. Panel: Error rate and breakdown (Tỷ lệ và phân rã lỗi)
* **Tên panel:** Error rate and breakdown
* **Nguồn dữ liệu:** `data/logs.jsonl` (sự kiện `request_received` và `request_failed`)
* **Chỉ số (Metric):** `error_type`
* **Hàm gom nhóm (Aggregations):** Tỷ lệ lỗi % (error_rate_pct), Số lượng theo loại lỗi (count_by_value)
* **Đơn vị:** % (phần trăm) và số lượng đếm
* **Ngưỡng cảnh báo (Threshold/SLO Line):** `error_rate_pct` <= 2% (Tỷ lệ lỗi dưới 2%)

### 4. Panel: Cost over time (Chi phí theo thời gian)
* **Tên panel:** Cost over time
* **Nguồn dữ liệu:** `data/logs.jsonl` (sự kiện `response_sent`)
* **Chỉ số (Metric):** `cost_usd`
* **Hàm gom nhóm (Aggregations):** Tổng chi phí mỗi phút (sum_by_minute), Tổng chi phí tích lũy (total)
* **Đơn vị:** USD (Đô la Mỹ)
* **Ngưỡng cảnh báo (Threshold/SLO Line):** `total` <= 2.5 USD (Ngân sách trần hàng ngày)

### 5. Panel: Input and output tokens (Lượng Token tiêu thụ)
* **Tên panel:** Input and output tokens
* **Nguồn dữ liệu:** `data/logs.jsonl` (sự kiện `response_sent`)
* **Chỉ số (Metric):** `tokens_in` và `tokens_out`
* **Hàm gom nhóm (Aggregations):** Tổng số token input/output đã dùng (sum_by_field)
* **Đơn vị:** tokens (Token)
* **Ngưỡng cảnh báo (Threshold/SLO Line):** Tổng số token tiêu thụ <= 50,000 tokens

### 6. Panel: Quality proxy (Chất lượng câu trả lời)
* **Tên panel:** Quality proxy
* **Nguồn dữ liệu:** `data/logs.jsonl` (sự kiện `response_sent`)
* **Chỉ số (Metric):** `quality_score` (Đánh giá chất lượng dựa trên thuật toán heuristic)
* **Hàm gom nhóm (Aggregations):** Điểm chất lượng trung bình (mean)
* **Đơn vị:** Điểm số (Từ 0.0 đến 1.0)
* **Ngưỡng cảnh báo (Threshold/SLO Line):** Điểm chất lượng trung bình `mean` >= 0.75
