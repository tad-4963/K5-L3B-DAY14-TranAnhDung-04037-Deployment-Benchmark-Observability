# Benchmark & Observability Report — Day 14

> Mọi con số dưới đây được lấy trực tiếp từ các file JSON trong `reports/`, CSV trong `benchmark-results/` và ảnh chụp thực tế trong `screenshots/`.

**Họ tên:** Tran Anh Dung (04037)
**Ngày chạy:** 26/11/2026
**Môi trường:** Windows 11 + WSL2 Ubuntu (Python 3.12 / 3.14), Docker Desktop 28.5.1

---

## 1. SLO của agent

| SLI | SLO | Lý do chọn ngưỡng này |
|---|---|---|
| p95 latency `/ask` | < 500 ms | Với mock LLM cơ bản ~120–180 ms + retrieval ~20 ms, ngưỡng 500 ms ở p95 đảm bảo 95% người dùng nhận phản hồi mượt (< 0.5s), đồng thời khớp ngưỡng mặc định của `load_test.py`. |
| Error rate `/ask` | < 2.0 % | `MOCK_ERROR_RATE` mặc định là 1%; đặt SLO ≤ 2% cho phép có error budget nhỏ cho lỗi upstream ngẫu nhiên nhưng vẫn phát hiện ngay khi lỗi tăng bất thường. |
| Accuracy trên golden dataset | ≥ 85 % (mục tiêu 100%) | Đảm bảo chất lượng câu trả lời không suy giảm khi cập nhật prompt/KB; dùng làm quality gate trong CI (`--min-accuracy 0.85` và không có regression). |

---

## 2. Benchmark hiệu năng (develop, `load_test.py`)

### 2.1 Concurrency vs latency (agent v2)

*(Nguồn: `reports/load_v2_c1.json`, `load_v2_c10.json`, `load_v2_c50.json`, `load_v2_c100.json` — 300 requests mỗi mức, SLO mặc định p95 ≤ 500 ms & error rate ≤ 2.0%)*

| Concurrency | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Error rate | SLO |
|---|---|---|---|---|---|---|
| 1 | 3.76 | 204.0 | 248.9 | 1703.0 | 0.33% | PASS |
| 10 | 45.03 | 196.0 | 239.1 | 545.6 | 0.67% | PASS |
| 50 | 93.21 | 216.1 | 526.0 | 1728.4 | 1.67% | FAIL |
| 100 | 42.04 | 742.5 | 4538.7 | 5060.9 | 1.67% | FAIL |

**Nhận xét:** RPS **không tăng tuyến tính** theo concurrency. Từ concurrency 1 → 10 → 50, RPS tăng mạnh (3.76 → 45.03 → 93.21 req/s) nhờ async I/O tận dụng thời gian chờ LLM. Tuy nhiên đến concurrency 50, p95 bắt đầu vượt ngưỡng SLO (526.0 ms > 500 ms), và ở concurrency 100 hệ thống **bão hoà hoàn toàn**: hàng đợi (queueing) và tranh chấp event loop trên 1 process uvicorn làm RPS tụt mạnh xuống 42.04 req/s còn p95/p99 vọt lên 4.5s–5.0s.

### 2.2 Tail latency

*(Nguồn: `reports/load_v2_slow_0.json`, `load_v2_slow_0.03.json`, `load_v2_slow_0.1.json` — 300 requests, concurrency = 20)*

| `MOCK_SLOW_RATE` | avg (ms) | p95 (ms) | p99 (ms) |
|---|---|---|---|
| 0 | 209.8 | 433.0 | 498.0 |
| 0.03 (mặc định) | 264.1 | 522.7 | 1700.5 |
| 0.1 | 341.5 | 1688.5 | 1719.1 |

**Nhận xét:** **p99 và p95** là hai chỉ số nhạy nhất với request chậm (tail latency). Khi `MOCK_SLOW_RATE` tăng từ `0` lên `0.03` (3% request chậm thêm 1.5s), `avg` chỉ tăng nhẹ `+54.3 ms` (209.8 → 264.1 ms, trông như vẫn nhanh), nhưng `p99` nhảy vọt từ `498.0 ms` lên `1700.5 ms` (+241%). Khi tăng lên `0.1` (> 5% request chậm), `avg` mới là `341.5 ms` nhưng cả `p95` lẫn `p99` đều vọt lên ~1.7s. Vì **average che giấu nhóm người dùng bị chậm ở đuôi phân phối**, SLO bắt buộc phải đặt theo percentile (`p95` / `p99`).

---

## 3. Benchmark chất lượng (develop, `eval/run_eval.py`)

*(Nguồn: `reports/eval_v1.json`, `reports/eval_v2.json`, `reports/eval_v2_fixed.json` — 23 câu trong `golden_dataset.jsonl`)*

| Chỉ số | Agent v1 | Agent v2 | Agent v2 (sau khi sửa KB) |
|---|---|---|---|
| Accuracy | 4.35% (1/23) | 91.3% (21/23) | 100.0% (23/23) |
| Avg tokens / câu | 56.8 | 108.8 | 114.1 |
| Tổng cost (USD) | $0.000400 | $0.000758 | $0.000794 |
| Cost / câu đúng (USD) | $0.00040035 | $0.00003607 | $0.00003453 |
| Quality gate | FAIL | PASS | PASS (0 regression) |

**Những câu v2 trả lời sai ban đầu và cách bạn sửa:**

| ID | Keyword bị thiếu | Bạn đã sửa gì |
|---|---|---|
| `security-02` | `token`, `hết hạn`, `chữ ký` | Thêm entry về `jwt` vào `KNOWLEDGE_BASE` trong `develop/utils/mock_llm.py` (và đồng bộ sang `production/utils/mock_llm.py`) giải thích sự khác nhau giữa API key và JWT (token có chữ ký số, thời điểm hết hạn). |
| `scaling-03` | `cpu`, `memory`, `custom metrics` | Thêm entry về `hpa` / `kubernetes` / `autoscal` vào `KNOWLEDGE_BASE` giải thích Kubernetes HPA scale số pod dựa trên CPU, memory hoặc custom metrics. |

**Nhận xét về trade-off chất lượng / chi phí / latency giữa v1 và v2:**
- Agent **v2** thêm bước retrieval (RAG) nên prompt dài hơn (avg tokens tăng gần gấp đôi: `56.8 → 108.8 → 114.1`), kéo theo tổng chi phí cho 23 câu tăng từ `$0.000400` lên `$0.000794` (~2×) và latency tăng thêm thời gian tìm kiếm (~20 ms).
- Tuy nhiên, accuracy nhảy vọt từ **4.35% (1/23)** lên **91.3% (21/23)** và **100.0% (23/23)** sau khi bổ sung KB. Nhờ đó, chỉ số phản ánh hiệu quả thực tế **cost / câu trả lời đúng** giảm hơn **11.5 lần** (`$0.00040035` → `$0.00003453`).
- **Quality gate trong CI:** Đã thêm workflow `.github/workflows/eval.yml` chạy `eval/run_eval.py --min-accuracy 0.85` trên mỗi Pull Request. Vì `run_eval.py` trả **exit code 1** khi accuracy thấp hơn ngưỡng hoặc có bất kỳ câu nào bị regression so với baseline, GitHub Actions sẽ đánh dấu job **FAIL** và tự động chặn merge PR cho tới khi sửa đạt chuẩn.

---

## 4. Observability stack (production)

### 4.1 Screenshot & Trả lời Exercise 7.4

- [x] Dashboard Grafana khi đang có tải (thấy rõ Golden Signals) — `screenshots/grafana-dashboard.png`
- [x] Một trace chậm trong Jaeger (thấy span nào chiếm thời gian) — `screenshots/jaeger-slow-trace.png`
- [x] Một trace lỗi trong Jaeger (có event `exception`) — `screenshots/jaeger-error-trace.png`
- [x] Trang Alerts của Prometheus với ≥ 2 alert đang **firing** — `screenshots/prometheus-alert-firing.png`

**Trả lời 4 câu hỏi Exercise 7.4:**
1. **p95 vs avg:** Trong chế độ bình thường (`MOCK_SLOW_RATE=0.03`), `avg` chỉ quanh ~215–240 ms trong khi `p95` ~250–260 ms và `p99` nhảy lên ~1700 ms; khi tăng tải chậm (`MOCK_SLOW_RATE=0.3`), `p95` vọt lên > 1.7s còn `avg` tăng ít hơn nhiều. Khoảng cách lớn giữa `avg` và `p95`/`p99` cho thấy có **tail latency** (một nhóm nhỏ request rất chậm bị trung bình che khuất).
2. **Panel "Requests/s theo instance":** Nginx chia traffic tương đối đều giữa các instance `agent` đang healthy theo cơ chế DNS round-robin (`server agent:8000 resolve`).
3. **Vì sao input tokens/s lớn hơn output tokens/s?** Vì agent v2 (RAG) gửi kèm `SYSTEM_PROMPT` + đoạn tài liệu `context` lấy từ `KNOWLEDGE_BASE` + câu hỏi của người dùng vào đầu vào, nên số input tokens luôn lớn hơn đáng kể so với câu trả lời ngắn ở đầu ra.
4. **`curl http://localhost:8080/metrics` trả về gì? Vì sao?** Trả về **HTTP `404 Not Found`** (đã kiểm chứng thực tế qua Nginx). Nguyên nhân: `nginx.conf` cố tình chặn `location = /metrics { return 404; }` để không công khai endpoint metrics ra internet (tránh lộ thông tin route, lưu lượng, phiên bản hệ thống); chỉ Prometheus trong mạng nội bộ `obs_net` mới scrape trực tiếp `agent:8000/metrics`.

### 4.2 Thí nghiệm "phá hệ thống"

*(Đã kiểm tra alert rules bằng `promtool test rules /p/alert_rules_test.yml` trước khi chạy thí nghiệm)*

| # | Thay đổi | Alert nào firing | Thời gian từ lúc đổi → firing | Panel nào phản ánh rõ nhất |
|---|---|---|---|---|
| A | `MOCK_ERROR_RATE=0.2` | `AgentHighErrorRate` (`for: 1m`) | **80.3 giây** (đo thực tế qua Prometheus API) | Golden Signals → **Error rate** (đỏ) & LLM → **Calls ok/error** |
| B | `MOCK_SLOW_RATE=0.3` | `AgentHighLatencyP95` (`for: 2m`) | ~140 giây (`pending` từ +20.2s, `for: 2m`) | Latency & Traffic → **p50/p95/p99/avg** & **LLM p95** |
| C | `LLM_MODEL=mock-llm-large` | `LLMCostBurnRateHigh` (`for: 2m`) | ~170 giây (`pending` từ +50.3s, `for: 2m`) | LLM → **Cost USD/giờ** & Golden Signals → **Cost 1h** |
| D | `docker pause` 1 instance | `AgentInstanceDown` (`for: 30s`) | **40.3 giây** (đo thực tế qua Prometheus API) | Golden Signals → **Instances** & Instances → **req/s theo instance** |
| E | `AGENT_VERSION=v1` | **Không có alert nào firing** | N/A | LLM → **Retrieval hit ratio** tụt về 0, bảng version đổi sang `v1` |

*(Ghi chú thí nghiệm D: Dùng `docker pause` giữ container trong Docker DNS nhưng không phản hồi scrape nên `up{job="agent"} == 0` kích hoạt `AgentInstanceDown`; lỗi 504 timeout xảy ra ở tầng Nginx nên không xuất hiện trên metric error rate của chính agent.)*

**Thí nghiệm E không làm alert nào firing. Bạn sẽ phát hiện loại sự cố này trong production bằng cách nào?**

Alert hạ tầng (error rate, latency, CPU, instance up) chỉ phát hiện hệ thống *chết hay chậm*, không biết câu trả lời *đúng hay sai*. Để phát hiện suy giảm chất lượng như thí nghiệm E trong production, cần kết hợp:
1. **Quality gate trong CI/CD:** chạy `eval/run_eval.py` trên golden dataset và chặn merge/deploy khi accuracy giảm hoặc có regression.
2. **Giám sát chất lượng online:** theo dõi `retrieval_hit_ratio`, tỷ lệ fallback/generic response, phản hồi người dùng (thumbs up/down), và chạy **LLM-as-a-judge** định kỳ trên mẫu traffic thật (vd 1–5%).

### 4.3 Debug bằng trace

Trace chậm nhất tìm được trong Jaeger (`http://localhost:16686/trace/d354fd80869ad53ae8b450f1abbc9339`):

- `trace_id`: `d354fd80869ad53ae8b450f1abbc9339`
- Tổng thời gian (`POST /ask`): **2035.06 ms** (`agent.run`: 2020.56 ms; `agent.retrieve_context`: 21.63 ms)
- Span chiếm nhiều thời gian nhất: **`chat mock-llm-large`** (**1998.05 ms**, **98.2%**) → chứng tỏ độ trễ đến từ upstream LLM, không phải từ logic retrieval hay FastAPI.
- Dòng log JSON tương ứng (grep từ `docker compose -p k5-day14-observability logs agent` theo `trace_id`):

```json
{"ts": "2026-11-26T13:28:38.857070+00:00", "level": "INFO", "service": "observable-agent", "instance": "4f7c7372a638", "event": "llm_call", "trace_id": "d354fd80869ad53ae8b450f1abbc9339", "span_id": "ce37903f33e093bd", "request_id": "a062037e89a9", "model": "mock-llm-large", "agent_version": "v2", "input_tokens": 95, "output_tokens": 55, "cost_usd": 0.000788, "llm_ms": 1996.8}
```

*(Trace lỗi tham khảo trong Jaeger: `trace_id = 6ab65ad809f86018def41e386a1d36c7`, khớp log `llm_error: Upstream LLM error: 503 Service Unavailable (mock)`.)*

---

## 5. Benchmark scaling (production, Locust headless, 100 users, 2 phút)

*(Nguồn: `benchmark-results/scale_1_stats.csv` và `benchmark-results/scale_3_stats.csv` — dòng `Aggregated`)*

| Số instance | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Failures |
|---|---|---|---|---|---|
| 1 | 65.78 | 190 | 240 | 1700 | 199 / 7876 (2.53%) |
| 3 | 66.18 | 190 | 250 | 1700 | 81 / 7921 (1.02%) |

*(Chi tiết riêng endpoint `POST /ask`: scale 1 đạt 60.11 req/s, p95 = 250 ms, p99 = 1700 ms, 187 failures; scale 3 đạt 59.76 req/s, p95 = 260 ms, p99 = 1700 ms, 81 failures và `GET /health` giảm từ 12 xuống 0 failures.)*

**Giải thích kết quả:** Scale từ 1 lên 3 instance **không cải thiện p50/p95/p99** (vẫn quanh 190 / 240–250 / 1700 ms) và RPS gần như giữ nguyên (~66 req/s). Nguyên nhân là **nút thắt không nằm ở CPU của FastAPI** (FastAPI async xử lý tốt 100 users có `wait_time`), mà nằm ở **độ trễ của upstream LLM** (`mock_llm` tốn 120–180 ms cơ bản và 3% request chậm +1500 ms — thể hiện rõ trên panel LLM latency và trace Jaeger chiếm 98.4% thời gian). Tuy nhiên, scale lên 3 instance giúp tăng **độ sẵn sàng (high availability)** và giảm rõ rệt lỗi kết nối/khởi động lại (`Failures` giảm từ 199 xuống 81 — đúng bằng 1% lỗi mô phỏng của LLM, `/health` lỗi = 0).

---

## 6. Kết luận

- 3 điều học được về benchmark & observability:
  1. **Không dùng average làm SLO:** Tail latency (p95/p99) mới phản ánh đúng trải nghiệm nhóm người dùng chờ lâu; chỉ 3% request chậm cũng đủ đẩy p99 tăng gấp 3–4 lần trong khi avg hầu như không đổi.
  2. **Benchmark hiệu năng và chất lượng phải đi song song:** Load test đo tốc độ/chịu tải, còn eval trên golden dataset + quality gate trong CI mới phát hiện được tụt chất lượng (như chuyển sang v1 mà alert hạ tầng vẫn xanh).
  3. **3 trụ cột Metrics – Traces – Logs liên kết chặt với nhau:** Prometheus/Grafana phát hiện bất thường ở mức tổng quan → Jaeger chỉ ra đúng span gây chậm (`chat mock-llm-small`) → `trace_id` truy ngược chính xác dòng log JSON chi tiết.
- Nếu đưa agent này lên production thật, sẽ thêm các metric / alert:
  - **Metric & alert tầng Load Balancer / Nginx** (bắt lỗi 502/504 và timeout bên ngoài agent).
  - **Metric chất lượng online** (`retrieval_hit_ratio`, tỷ lệ fallback, điểm đánh giá LLM-as-a-judge / user feedback).
  - **Cảnh báo ngân sách theo từng tenant/API key** và kết nối **Alertmanager** gửi thông báo tới Slack/PagerDuty.
