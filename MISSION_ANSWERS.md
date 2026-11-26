# Day 14 Lab — Mission Answers

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns phát hiện trong `01-localhost-vs-production/develop/app.py`

1. **Hardcode secrets trong mã nguồn (dòng 17–18):**
   - `OPENAI_API_KEY = "sk-hardcoded-fake-key-never-do-this"` và `DATABASE_URL = "postgresql://admin:password123@localhost:5432/mydb"`.
   - Nếu push lên GitHub public (hoặc bị lộ repo), bot quét có thể đánh cắp key/mật khẩu DB ngay lập tức.
   - *Cách `production` sửa:* đọc từ biến môi trường trong `config.py` (`os.getenv("OPENAI_API_KEY", "")`, dòng 27) và cung cấp `.env.example` (không commit `.env`).
2. **In secret ra log bằng `print()` (dòng 33–38):**
   - `print(f"[DEBUG] Using key: {OPENAI_API_KEY}")` (dòng 34) làm lộ trực tiếp API key vào stdout/log aggregator, đồng thời `print()` không có timestamp, log level hay cấu trúc để tìm kiếm.
   - *Cách `production` sửa:* dùng `logging` với định dạng JSON có cấu trúc (`production/app.py` dòng 28–32, 111–122) và tuyệt đối không log secret.
3. **Hardcode cấu hình & bật cứng chế độ debug/reload (dòng 21–22, 51–53):**
   - `DEBUG = True`, `MAX_TOKENS = 500`, `host="localhost"`, `port=8000`, `reload=True`.
   - `host="localhost"` khiến container không nhận được traffic từ bên ngoài; `port=8000` cứng không khớp với `PORT` do Railway/Render cấp; `reload=True` tốn CPU/RAM và gây rò rỉ tài nguyên trên production.
   - *Cách `production` sửa:* đọc `HOST` (`0.0.0.0`), `PORT`, `DEBUG`, `MAX_TOKENS` từ env trong `config.py` (dòng 17–29) và truyền vào `uvicorn.run(...)` (`production/app.py` dòng 194–199).
4. **Không có Health Check / Readiness Check (dòng 42–43):**
   - Không có `/health` hay `/ready`, nên nền tảng cloud / load balancer không biết container còn sống hay đã sẵn sàng nhận traffic để tự restart hoặc điều hướng.
   - *Cách `production` sửa:* cung cấp `GET /health` (liveness, dòng 135–149) và `GET /ready` (readiness, trả 503 nếu chưa sẵn sàng, dòng 152–161).
5. **Không có Graceful Shutdown (không có `lifespan` hay xử lý `SIGTERM`):**
   - Khi container dừng hoặc redeploy, process bị cắt đột ngột làm hỏng các request đang xử lý dở (in-flight requests) và không đóng kết nối DB/Redis sạch sẽ.
   - *Cách `production` sửa:* dùng `lifespan` của FastAPI (dòng 39–68) kết hợp đăng ký `signal.SIGTERM` (dòng 180–189) để hạ `is_ready = False`, chờ hoàn tất request đang chạy rồi mới tắt.
6. **Thiếu validate input chặt chẽ & cấu hình CORS (dòng 30–31):**
   - Endpoint `POST /ask` nhận `question` qua query string thay vì JSON body, không kiểm tra chuỗi rỗng và không giới hạn CORS origins.
   - *Cách `production` sửa:* nhận JSON body, kiểm tra rỗng trả `422` (dòng 102–108), cấu hình `CORSMiddleware` với `ALLOWED_ORIGINS` từ env (dòng 77–82).

### Exercise 1.2: Kết quả chạy bản `develop`

Lệnh chạy & gọi thử (theo lưu ý K5: bản `develop` nhận `question` qua query param):
```bash
curl -s -i -X POST "http://localhost:8000/ask?question=Hello"
```

Output thực tế:
```text
HTTP/1.1 200 OK
date: Thu, 26 Nov 2026 07:42:13 GMT
server: uvicorn
content-length: 95
content-type: application/json

{"answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}
```

Log server in ra stdout (cho thấy lỗ hổng lộ secret):
```text
[DEBUG] Got question: Hello
[DEBUG] Using key: sk-hardcoded-fake-key-never-do-this
[DEBUG] Response: Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé.
```

**Quan sát:** Ứng dụng chạy được trên máy cá nhân, nhưng hoàn toàn không sẵn sàng cho production (lộ API key trong code và log, bind `localhost`, cố định port, thiếu health check và graceful shutdown).

### Exercise 1.3: Chạy bản `production` và bảng so sánh

Kết quả gọi thử bản `production`:
```text
GET /health → {"status":"ok","uptime_seconds":1.2,"version":"1.0.0","environment":"development","timestamp":"2026-11-26T07:42:17.519532+00:00"}
GET /ready  → {"ready":true}
POST /ask   → {"question":"Hello","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận.","model":"gpt-4o-mini"}
```

| Feature | Develop (`basic`) | Production (`advanced`) | Tại sao quan trọng? |
| --- | --- | --- | --- |
| **Config & Secrets** | Hardcode trong `app.py` (`OPENAI_API_KEY`, `DATABASE_URL`, `MAX_TOKENS`) | Đọc từ biến môi trường qua `config.py` + `validate()`, mẫu trong `.env.example` | Tuân thủ 12-Factor App: tách cấu hình khỏi code, đổi dễ giữa dev/staging/prod, tránh lộ secret trên Git và fail-fast khi thiếu cấu hình bắt buộc ở production. |
| **Host & Port** | Cố định `localhost:8000`, `reload=True` | `HOST=0.0.0.0`, `PORT` từ env, `reload=settings.debug` | Trong Docker/Cloud, app phải nghe trên `0.0.0.0` và cổng do platform inject qua `PORT`; tắt auto-reload để tránh tốn tài nguyên và mất ổn định. |
| **Health / Readiness Check** | Không có | `GET /health` (liveness) và `GET /ready` (readiness, trả 503 khi chưa sẵn sàng) | Platform dựa vào `/health` để tự khởi động lại container bị treo, và load balancer dựa vào `/ready` để chỉ gửi traffic tới instance đã khởi tạo xong. |
| **Logging** | `print()` dạng chuỗi tự do, in cả API key | `logging` xuất JSON có cấu trúc (`time`, `level`, `msg`), không log secret | Log JSON giúp hệ thống giám sát (Loki, Datadog, ELK) tự động parse, lọc, đếm lỗi và cảnh báo; không log secret giúp tránh rò rỉ thông tin nhạy cảm. |
| **Graceful Shutdown** | Không xử lý — tắt đột ngột | `lifespan` + handler `SIGTERM` (hạ `is_ready`, chờ request đang chạy xong) | Khi scale down hoặc rolling deploy, không cắt ngang request của người dùng và đóng tài nguyên/kết nối sạch sẽ, tránh lỗi 502/mất dữ liệu. |
| **Security & Validation** | Không có CORS, nhận query param không kiểm tra | `CORSMiddleware` đọc `ALLOWED_ORIGINS`, nhận JSON body và trả `422` nếu thiếu `question` | Kiểm soát nguồn gọi hợp lệ từ trình duyệt và từ chối input sai sớm với mã lỗi HTTP rõ ràng. |

---

## Part 2: Docker

### Exercise 2.1: Trả lời 4 câu hỏi về `02-docker/develop/Dockerfile`

1. **Base image là gì?** `python:3.11` (bản đầy đủ gồm Debian + Python + nhiều công cụ hệ thống, dung lượng lớn).
2. **Working directory là gì?** `/app` (`WORKDIR /app`), nơi chứa `requirements.txt`, `app.py` và `utils/` bên trong container.
3. **Tại sao `COPY requirements.txt` trước khi copy code?** Để tận dụng **Docker layer cache**. Vì `requirements.txt` ít thay đổi hơn mã nguồn `app.py`, khi sửa code và build lại, Docker tái sử dụng layer cache của bước `RUN pip install --no-cache-dir -r requirements.txt` thay vì tải và cài lại toàn bộ dependencies từ đầu.
4. **`CMD` vs `ENTRYPOINT` khác nhau thế nào?**
   - `CMD` cung cấp lệnh hoặc tham số mặc định khi chạy container và **có thể bị ghi đè** dễ dàng bằng đối số ở cuối lệnh `docker run`.
   - `ENTRYPOINT` cố định tiến trình chính của container (khó ghi đè trừ khi dùng `--entrypoint`). Khi kết hợp cả hai, `ENTRYPOINT` là lệnh chạy chính còn `CMD` đóng vai trò tham số mặc định cho nó.

### Exercise 2.2: Build và chạy container bản `develop`

Build từ gốc repo:
```bash
docker build -f 02-docker/develop/Dockerfile -t my-agent:develop .
docker run -d --rm --name cp2-dev -p 8000:8000 my-agent:develop
```

Kết quả test thực tế:
```text
GET http://localhost:8000/health
→ {"status":"ok","uptime_seconds":2.6,"container":true}

POST http://localhost:8000/ask?question=What%20is%20Docker%3F
→ {"answer":"Container là cách đóng gói app để chạy ở mọi nơi. Build once, run anywhere!"}
```

### Exercise 2.3: Multi-stage build và so sánh kích thước image

- **Stage 1 (`builder` — `python:3.11-slim`):** cài các build tools (`gcc`, `libpq-dev`) và chạy `pip install --no-cache-dir --user -r requirements.txt` vào `/root/.local`.
- **Stage 2 (`runtime` — `python:3.11-slim`):** bắt đầu từ image sạch, tạo user non-root `appuser`, chỉ `COPY --from=builder` thư mục `/root/.local` sang `/home/appuser/.local`, copy `main.py` và `utils/mock_llm.py`, cấu hình `HEALTHCHECK` và `CMD ["uvicorn", ...]`.
- **Tại sao image nhỏ hơn?** Loại bỏ hoàn toàn base image đầy đủ (`python:3.11`), bỏ toàn bộ compiler/header (`gcc`, `libpq-dev`, `apt` cache) ở stage `builder`, chỉ giữ đúng runtime Python và các package đã cài.

Kết quả đo thực tế bằng `docker images my-agent`:
```text
REPOSITORY   TAG        IMAGE ID       CREATED              SIZE
my-agent     advanced   e669174e1b63   7 seconds ago        240MB
my-agent     develop    fc0e0fa56ca2   About a minute ago   1.67GB
```
- **Develop (`my-agent:develop`):** `1.67 GB` (~1,670 MB)
- **Production (`my-agent:advanced`):** `240 MB`
- **Chênh lệch:** giảm **`85.6%`** (nhỏ hơn gần 7 lần).

### Exercise 2.4: Docker Compose stack (`02-docker/production/`)

Sơ đồ kiến trúc (các service giao tiếp qua bridge network `internal`, chỉ `nginx` mở cổng ra host):
```text
Client (Host)
   │  HTTP :80 / HTTPS :443
   ▼
┌─────────────────────┐
│  nginx (alpine)     │  Reverse proxy + rate limit (10r/s) + security headers
└─────────┬───────────┘
          │  http://agent:8000  (network: internal)
          ▼
┌─────────────────────┐
│  agent (FastAPI)    │  Port 8000 (không expose ra host), depends_on healthy
└────┬───────────┬────┘
     │ :6379     │ :6333
     ▼           ▼
┌─────────┐  ┌──────────────┐
│  redis  │  │    qdrant    │
│7-alpine │  │   v1.9.0     │
└────┬────┘  └──────┬───────┘
     ▼              ▼
[redis_data]  [qdrant_data]   (Docker volumes lưu dữ liệu bền vững)
```

Trạng thái stack (`docker compose -p k5-day14-docker ps`):
- `k5-day14-docker-nginx-1` (`nginx:alpine`, `0.0.0.0:80->80/tcp`, `443->443/tcp`)
- `k5-day14-docker-agent-1` (`Up (healthy)`, `8000/tcp`)
- `k5-day14-docker-redis-1` (`redis:7-alpine`, `Up (healthy)`, `6379/tcp`)
- `k5-day14-docker-qdrant-1` (`qdrant/qdrant:v1.9.0`, `Up (healthy)`, `6333-6334/tcp`)

Kết quả test qua Nginx:
```text
GET http://localhost/health
HTTP/1.1 200 OK
Server: nginx
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block

{"status":"ok","uptime_seconds":7.5,"version":"2.0.0","timestamp":"2026-11-26T07:54:38.329447"}

POST http://localhost/ask -d '{"question": "Explain microservices"}'
HTTP/1.1 200 OK
{"answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}
```
*(Đã dọn dẹp stack bằng `docker compose -p k5-day14-docker down -v` sau khi test.)*

---

## Part 3: Cloud Deployment

### Exercise 3.2: Deploy Agent Part 6 (`06-lab-complete/`) lên Render

- **Platform:** Render (Web Service Docker + Render Key Value / Redis Free)
- **Public URL:** https://k5-l3b-day14-trananhdung-04037.onrender.com
- **Screenshots:** `screenshots/dashboard.png`, `screenshots/running.png`, `screenshots/test.png`
- **Kết quả 4 lệnh tự kiểm CP6:** `GET /health` → `200`, `GET /ready` → `200` (kết nối thành công Render Key Value/Redis), `POST /ask` không key → `401`, `POST /ask` có `X-API-Key` → `200` (chi tiết trong `DEPLOYMENT.md` và `screenshots/test.png`).

### So sánh `railway.toml` và `render.yaml`

| Tiêu chí | `railway.toml` (Railway) | `render.yaml` (Render Blueprint) | Vì sao khác nhau? |
| --- | --- | --- | --- |
| **Định dạng & phạm vi** | TOML, chỉ cấu hình **1 service** (build & deploy) | YAML, khai báo **toàn bộ hạ tầng** (`services`, Web Service, Redis/Key Value, Disk, Cron…) | Railway hướng tới thao tác nhanh qua CLI/Dashboard cho từng service; Render hỗ trợ Infrastructure-as-Code (Blueprint) để đồng bộ nhiều service cùng lúc từ Git. |
| **Cấu hình build** | `[build]` chọn `builder = "DOCKERFILE"` hoặc `"NIXPACKS"` | `runtime: docker` (hoặc `python` + `buildCommand`, `startCommand`) | Railway tự phát hiện stack bằng Nixpacks/Dockerfile gọn nhẹ; Render tách rõ `runtime` và lệnh build/start cho từng service. |
| **Quản lý biến môi trường & secrets** | Không khai báo trong `railway.toml`; đặt qua `railway variables set` hoặc Dashboard | Khai báo trực tiếp trong mục `envVars:` với `value`, `sync: false` (nhập tay trên Dashboard) hoặc `generateValue: true` (tự sinh secret) | Render muốn mọi biến môi trường được khai báo minh bạch như code (IaC) nhưng vẫn bảo vệ secret không bị commit vào Git. |
| **Health check & Restart** | `healthcheckPath = "/health"`, `healthcheckTimeout = 30`, `restartPolicyType = "ON_FAILURE"`, `restartPolicyMaxRetries = 3` | `healthCheckPath: /health`, `plan: free`, `region: singapore`, `autoDeploy: true` | Railway cho chỉnh chi tiết chính sách retry/timeout trong file; Render cho chọn `region` và `plan` trực tiếp trong Blueprint. |

### Exercise 3.3: Phân tích CI/CD Pipeline của GCP Cloud Run (`cloudbuild.yaml` & `service.yaml`)

Khi push code lên nhánh `main`, Google Cloud Build chạy tuần tự 4 bước trong `cloudbuild.yaml`:
1. **`test` (`python:3.11-slim`):** cài `requirements.txt` + `pytest` và chạy toàn bộ unit test; nếu fail sẽ dừng pipeline ngay.
2. **`build` (`gcr.io/cloud-builders/docker`):** build Docker image từ `Dockerfile`, gắn tag theo `$COMMIT_SHA` và `latest`, tận dụng `--cache-from` từ image `latest` trước đó.
3. **`push`:** đẩy toàn bộ tag image lên Google Container Registry (`gcr.io/$PROJECT_ID/ai-agent`).
4. **`deploy` (`gcloud run deploy`):** triển khai image mới lên Cloud Run (`asia-southeast1`), cấu hình `min-instances=1` (tránh cold start), `max-instances=10`, giới hạn CPU/RAM (`1 CPU / 512Mi`), inject biến môi trường và lấy secret an toàn từ **Secret Manager** (`--set-secrets`). File `service.yaml` (Knative Service IaC) mô tả tương đương cấu hình runtime này kèm `containerConcurrency: 80`, `livenessProbe` (`/health`) và `startupProbe` (`/ready`).

---

## Part 4: API Security

### Exercise 4.1: API Key Authentication (`04-api-gateway/develop/app.py`)

- **Kiểm tra ở đâu:** Dependency `verify_api_key` (dòng 39–54) đọc header `X-API-Key` qua `APIKeyHeader(name="X-API-Key", auto_error=False)` và được gắn vào `/ask` bằng `Depends(verify_api_key)` (dòng 70). `/health` và `/` để public.
- **Sai hoặc thiếu key:** Thiếu key → `401 Unauthorized`; sai key → `403 Forbidden`.
- **Cách rotate key:** Đọc `AGENT_API_KEY` từ biến môi trường (dòng 35); khi cần xoay vòng key không gián đoạn, hỗ trợ danh sách nhiều key hợp lệ (vd `AGENT_API_KEYS=old_key,new_key`), chuyển client sang key mới rồi gỡ key cũ.

Kết quả test thực tế (`AGENT_API_KEY=secret-key-123`):

```text
# Không có X-API-Key → 401
HTTP/1.1 401 Unauthorized
content-type: application/json

{"detail":"Missing API key. Include header: X-API-Key: <your-key>"}

# Sai X-API-Key → 403
HTTP/1.1 403 Forbidden
content-type: application/json

{"detail":"Invalid API key."}

# Đúng X-API-Key → 200
HTTP/1.1 200 OK
content-type: application/json

{"question":"Hello","answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}
```

### Exercise 4.2 & 4.3: JWT Authentication & Rate Limiting (`04-api-gateway/production/`)

- **JWT flow (`auth.py`):** Client gửi `POST /auth/token` với `{"username": "student", "password": "demo123"}` → server tạo JWT ký bằng `HS256` chứa `sub`, `role`, `iat`, `exp` (60 phút). Khi gọi `POST /ask`, `verify_token` giải mã và kiểm tra chữ ký + hạn dùng mà không cần tra DB (stateless auth).
- **Rate limiter (`rate_limiter.py`):**
  - **Thuật toán:** **Sliding Window** dùng `deque` lưu timestamp của từng request trong cửa sổ `window_seconds=60` giây; mỗi request mới sẽ `popleft()` các timestamp cũ hơn `now - 60`, kiểm tra `len(window) >= max_requests`.
  - **Giới hạn:** `rate_limiter_user` = **10 requests/phút** (`student`), `rate_limiter_admin` = **100 requests/phút** (`teacher`).
  - **Bypass / nâng hạn mức cho admin:** Trong `app.py` (dòng 141), chọn limiter theo `role` (`rate_limiter_admin if role == "admin" else rate_limiter_user`), hoặc có thể bỏ qua bước kiểm tra nếu `role == "admin"`.
  - *(Lưu ý production: `deque` trong RAM không chia sẻ giữa nhiều worker/instance và mất khi restart → cần chuyển sang Redis Sorted Set như Part 6.)*

Kết quả test thực tế với tài khoản `student` (token đã che: `eyJhbGciOiJIUzI1Ni...<MASKED>`):

```text
# Request #01 (200 OK)
HTTP/1.1 200 OK
x-content-type-options: nosniff
x-frame-options: DENY
x-xss-protection: 1; mode=block
referrer-policy: strict-origin-when-cross-origin
content-type: application/json

{"question":"Explain JWT","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận.","usage":{"requests_remaining":9,"budget_remaining_usd":1.9e-05}}

# Vòng lặp Request #02..#12:
Request #02..#10: HTTP/1.1 200 OK
Request #11:      HTTP/1.1 429 Too Many Requests

# Chi tiết response 429 (Request #11):
HTTP/1.1 429 Too Many Requests
x-ratelimit-limit: 10
x-ratelimit-remaining: 0
x-ratelimit-reset: 1795681835
retry-after: 59
content-type: application/json

{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
```

### Exercise 4.4: Cost Guard (`cost_guard.py` & thiết kế với Redis)

- **Vì sao cần cả Rate Limit và Cost Guard:**
  - **Rate limit** bảo vệ **tốc độ** (chống spam/DDoS, bảo vệ CPU/băng thông theo số request/phút).
  - **Cost guard** bảo vệ **ngân sách tiền** (một request LLM với prompt dài hoặc model đắt tốn gấp hàng chục lần request ngắn; user gọi chậm dưới rate limit vẫn có thể đốt hết ngân sách nếu không có cost guard).
- **Cách triển khai với Redis (stateless, dùng chung giữa nhiều instance):**
  - Dùng key theo chu kỳ, ví dụ theo ngày `cost:{user_id}:{YYYY-MM-DD}` hoặc theo tháng `budget:{user_id}:{YYYY-MM}`.
  - **Trước khi gọi LLM (`check_budget`):** đọc tổng chi phí hiện tại từ Redis (`GET`), nếu `current >= budget` (hoặc `current + estimated_cost > budget`) thì từ chối ngay với **HTTP `402 Payment Required`** (không gọi LLM).
  - **Sau khi gọi LLM (`record_cost`):** tính chi phí theo số `input_tokens` và `output_tokens`, cộng dồn nguyên tử bằng `INCRBYFLOAT` và đặt TTL (`EXPIRE`, vd 2 ngày cho daily hoặc 32 ngày cho monthly) để tự động reset sang chu kỳ mới.

---

## Part 5: Scaling & Reliability

### Exercise 5.1: Health Checks — Liveness (`/health`) vs Readiness (`/ready`)

- **`GET /health` (Liveness probe):** Kiểm tra *process còn sống không?* Luôn trả `200 OK` khi tiến trình còn hoạt động bình thường (kể cả khi dependency ngoài như Redis tạm thời gián đoạn). Nếu trả về lỗi hoặc timeout, orchestrator (Docker/K8s/Railway) sẽ **restart** container.
- **`GET /ready` (Readiness probe):** Kiểm tra *instance đã sẵn sàng nhận traffic chưa?* Kiểm tra cờ `_is_ready` và kết nối tới dependency (`_redis.ping()`). Nếu đang khởi động, đang shutdown hoặc mất kết nối Redis → trả **`503 Service Unavailable`** để Load Balancer tạm thời **rút instance khỏi pool** mà không restart oan.

### Exercise 5.2: Graceful Shutdown (`05-scaling-reliability/develop/app.py`)

- Khi nhận `SIGTERM` (lúc `docker stop` hoặc rolling deploy), ứng dụng:
  1. Hạ `_is_ready = False` để `/ready` trả `503` → Load Balancer ngừng gửi request mới vào instance này.
  2. Theo dõi `_in_flight_requests` qua middleware và chờ các request đang xử lý hoàn tất (tối đa `timeout_graceful_shutdown=30` giây).
  3. Đóng kết nối tài nguyên rồi thoát sạch với exit code `0` (tránh bị `SIGKILL` cắt ngang request).
- *Lưu ý kỹ thuật:* Uvicorn đã tự bắt `SIGTERM` để kích hoạt `lifespan` shutdown; nếu tự đăng ký `signal.signal(signal.SIGTERM, ...)` thì phải giữ/gọi lại handler cũ của uvicorn, nếu không process sẽ bị treo và không tự thoát.

### Exercise 5.3: Stateless Design (`05-scaling-reliability/production/app.py`)

- **Vì sao state trong RAM hỏng khi chạy nhiều instance:** Mỗi container có bộ nhớ RAM riêng. Nếu lưu `conversation_history` trong biến dict của process, request #1 rơi vào Instance 1 (lưu vào RAM Instance 1), request #2 được Nginx chuyển sang Instance 2 sẽ không thấy lịch sử hội thoại trước đó — và khi container restart toàn bộ state bị mất.
- **Giải pháp:** Tách toàn bộ session/history ra **Redis** (`save_session` dùng `setex` với TTL 3600s, `load_session` dùng `get`). Bất kỳ instance nào cũng đọc/ghi chung một nguồn sự thật.

### Exercise 5.4 & 5.5: Load Balancing (3 replicas) & kết quả `test_stateless.py`

Khởi chạy stack `05-scaling-reliability/production/` với 3 agent instances (`k5-day14-scaling-agent-1/2/3`, đều `healthy`), `redis:7-alpine` (`healthy`) và `nginx:alpine` (load balancer round-robin với `proxy_next_upstream error timeout http_503`):

Kết quả chạy `test_stateless.py` (5 request liên tiếp cùng `session_id`):
```text
============================================================
Stateless Scaling Demo
============================================================

Session ID: c848bbdb-d84c-4a99-a8fd-e2fc5ef8b213

Request 1: [instance-f01c81] — Q: What is Docker?
Request 2: [instance-880c15] — Q: Why do we need containers?
Request 3: [instance-873d84] — Q: What is Kubernetes?
Request 4: [instance-f01c81] — Q: How does load balancing work?
Request 5: [instance-880c15] — Q: What is Redis used for?

Total requests: 5
Instances used: {'instance-f01c81', 'instance-880c15', 'instance-873d84'}
✅ All requests served despite different instances!

--- Conversation History ---
Total messages: 10
✅ Session history preserved across all instances via Redis!
```

**Giải thích kết quả:** 5 request trong cùng một phiên chat được Nginx phân tán đều qua cả 3 instance (`instance-f01c81`, `instance-880c15`, `instance-873d84`), nhưng khi gọi `GET /chat/{session_id}/history` vẫn nhận đủ **10/10 messages** (5 user + 5 assistant) không sót lượt nào vì toàn bộ trạng thái nằm tập trung trong Redis. *(Đã dọn dẹp stack bằng `docker compose -p k5-day14-scaling down -v`.)*

---

## Part 6: Final Project — Output `check_production_ready.py`

Chạy đầy đủ trong WSL2 Ubuntu (`python check_production_ready.py` tại `06-lab-complete/`):

```text
================================================================
  📋 Checklist Deliverable
     ✅ Dockerfile (multi-stage, < 500 MB)
     ✅ docker-compose.yml (agent + redis)
     ✅ .dockerignore
     ✅ Health check endpoint (GET /health)
     ✅ Readiness endpoint (GET /ready)
     ✅ API Key authentication
     ✅ Rate limiting
     ✅ Cost guard
     ✅ Config từ environment variables
     ✅ Structured logging
     ✅ Graceful shutdown
     ✅ Public URL ready (Railway / Render config)
----------------------------------------------------------------
  Result: 12/12 tiêu chí đạt · 43/43 checks passed
  🎉 PASS 12/12 — PRODUCTION READY! Deploy nào!
================================================================
```

Một số thông số đo thực tế từ script chấm:
- Docker image multi-stage (`python:3.11-slim`, user non-root `appuser`): **69 MB** (< 500 MB).
- `docker stop` tắt êm: **exit code 0, 1.2s** (< 10s); `SIGTERM` khi đang có request: request vẫn trả `200`, process thoát **exit code 0**.
- Rate limit Redis sliding window: chặn `429` sau đúng 5 request (`RATE_LIMIT_PER_MINUTE=5`), sau khi restart agent vẫn trả `429`.
- Structured logging: 12/12 dòng log của app là JSON hợp lệ.

---

## AI Log

| Bước | Hỏi AI gì | Nhận gì | Tự kiểm tra / Chỉnh sửa |
| --- | --- | --- | --- |
| CP0 | Hướng dẫn cài Ubuntu WSL2 tích hợp Docker Desktop | Các lệnh `wsl --install -d Ubuntu`, bật WSL Integration trong Docker Desktop, cài `python3` | Tự chạy cài đặt trên máy, kiểm tra `os.name == posix` và `docker --version` thành công |
| CP1 | Hỗ trợ phân tích anti-patterns trong `01-localhost-vs-production/develop/app.py` và lập bảng so sánh với `production/app.py` | Danh sách 6 anti-patterns kèm dòng code và bảng so sánh theo 12-Factor App | Tự chạy cả 2 bản `develop` và `production`, gọi `curl` xác nhận output thực tế và đối chiếu từng dòng code |
| CP2 | Hỗ trợ tóm tắt giải thích Dockerfile, multi-stage và vẽ sơ đồ kiến trúc Docker Compose | Câu trả lời 4 câu hỏi 2.1, giải thích 2 stage và sơ đồ 4 services | Tự build `my-agent:develop` (1.67GB) và `my-agent:advanced` (240MB), chạy Compose stack với Nginx/Redis/Qdrant và tự test `curl` lấy số đo thật |
| CP3 | Hỗ trợ phân tích cơ chế JWT, sliding window rate limiter và thiết kế Redis cost guard | Tóm tắt luồng auth, thuật toán rate limit và cách dùng Redis cho cost guard | Tự chạy `04-api-gateway/develop` và `production`, test `curl -i` thu output thật cho 401/403/200/429 (che token) |
| CP4 | Hỗ trợ tổng hợp phân tích liveness/readiness, graceful shutdown và xử lý xung đột cổng 8080 bằng compose override tạm | Phân tích Part 5 và lệnh chạy stack 3 replicas + `test_stateless.py` | Tự chạy stack 3 agent + Redis + Nginx, xác nhận 5 request phân tán qua 3 instance và giữ đủ 10 messages trong Redis, sau đó dọn stack sạch |
| CP5 | Hỗ trợ hoàn thiện các file TODO trong `06-lab-complete/` (`app/`, `Dockerfile`, `docker-compose.yml`, `.dockerignore`, `.env.example`, `railway.toml`, `render.yaml`) theo hợp đồng của bài lab | Mã nguồn đầy đủ cho 12 tiêu chí (env config, Redis lazy client, API key auth, sliding-window rate limiter, cost guard, JSON logging, lifespan shutdown, multi-stage Docker) | Tự kiểm tra tĩnh 28/28 và chạy đầy đủ `python check_production_ready.py` trong WSL2 Ubuntu đạt `PASS 12/12` (43/43 checks, image 69 MB, `docker stop` 1.2s) |
| CP6 | Hỗ trợ hướng dẫn deploy Render (`06-lab-complete/` + Render Key Value Redis), so sánh `railway.toml` vs `render.yaml`, phân tích Cloud Run CI/CD và tạo `DEPLOYMENT.md` | Hướng dẫn cấu hình Render, bảng so sánh, mô tả 4 bước `cloudbuild.yaml` và mẫu `DEPLOYMENT.md` | Tự tạo Key Value + Web Service trên Render, đặt env vars trên Dashboard, kiểm tra thực tế URL public (`200 / 200 / 401 / 200`) và chụp ảnh bằng chứng |
| CP7 | Hỗ trợ thêm Histogram `agent_question_length_chars`, bổ sung 2 entry `KNOWLEDGE_BASE`, viết `.github/workflows/eval.yml` và tổng hợp phần 1–3 `BENCHMARK_REPORT.md` | Đoạn code metric, 2 entry KB (`jwt`, `hpa`), workflow CI và nhận xét trade-off | Tự chạy toàn bộ 7 load test (`c1..c100`, `slow 0/0.03/0.1`) và 3 eval (`v1`, `v2`, `v2_fixed` đạt 23/23 = 100%, 0 regression), đối chiếu 100% số liệu với 10 file JSON trong `reports/` |
| CP8 | Hỗ trợ sửa lỗi thiếu `PYTHONUSERBASE` trong `production/Dockerfile`, chạy Locust headless scaling 1 vs 3, thí nghiệm chaos kích hoạt 4 alert firing và điền mục 4–6 `BENCHMARK_REPORT.md` | Bản vá 1 dòng Dockerfile, script chạy Locust + chaos và tổng hợp phân tích tracing/alerts/scaling | Tự kiểm chứng `promtool test rules`, đối chiếu 100% số liệu `scale_1_stats.csv`/`scale_3_stats.csv`, đối chiếu `trace_id` với log JSON, chụp đủ 4 ảnh Grafana/Jaeger/Prometheus và dọn sạch stack Docker |
