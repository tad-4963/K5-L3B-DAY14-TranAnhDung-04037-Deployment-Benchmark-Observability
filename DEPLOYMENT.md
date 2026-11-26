# Deployment Information

## Public URL
https://k5-l3b-day14-trananhdung-04037.onrender.com

## Platform
Render (Web Service — Docker runtime + Render Key Value / Redis Free)

## Test Commands

Đặt biến môi trường trước khi chạy kiểm tra:
```bash
export BASE="https://k5-l3b-day14-trananhdung-04037.onrender.com"
export AGENT_API_KEY="<YOUR_AGENT_API_KEY>"
```

### 4 lệnh tự kiểm CP6
```bash
# 1. Liveness probe → 200
curl -sS -o /dev/null -w '%{http_code}\n' "$BASE/health"

# 2. Readiness probe (kiểm tra kết nối Redis trên cloud) → 200
curl -sS -o /dev/null -w '%{http_code}\n' "$BASE/ready"

# 3. Gọi /ask không có API key → 401
curl -sS -o /dev/null -w '%{http_code}\n' -X POST "$BASE/ask" \
  -H 'Content-Type: application/json' \
  -d '{"question":"Hello"}'

# 4. Gọi /ask có X-API-Key hợp lệ → 200
curl -sS -o /dev/null -w '%{http_code}\n' -X POST "$BASE/ask" \
  -H 'Content-Type: application/json' \
  -H "X-API-Key: $AGENT_API_KEY" \
  -d '{"question":"Hello"}'
```

## Environment Variables Set (trên Render Dashboard — không ghi trong code)
- `ENVIRONMENT=production`
- `LOG_LEVEL=INFO`
- `RATE_LIMIT_PER_MINUTE=10`
- `DAILY_BUDGET_USD=10.0`
- `AGENT_API_KEY` *(secret đặt trên Render Dashboard)*
- `REDIS_URL` *(Internal Connection URL của Render Key Value / Redis)*

## Screenshots
- [Deployment dashboard](screenshots/dashboard.png)
- [Service running](screenshots/running.png)
- [Test results](screenshots/test.png)
