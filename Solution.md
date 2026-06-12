# Day 12 Lab - Mission Answers

> **Student Name:** Phùng Gia Bảo  
> **Student ID:** 2A202600579  
> **Date:** June 12, 2026

---

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns found
Trong file `01-localhost-vs-production/develop/app.py`, các anti-patterns (lỗi thiết kế) được tìm thấy bao gồm:
1. **Hardcoded API Key và Secrets**: Biến `OPENAI_API_KEY` và `DATABASE_URL` bị gán cứng giá trị nhạy cảm trong code. Nếu commit lên GitHub sẽ dẫn đến lộ thông tin bảo mật và lạm dụng chi phí.
2. **Không có Configuration Management**: Các cấu hình như `DEBUG` và `MAX_TOKENS` bị gán cứng thay vì tải động qua environment variables (biến môi trường), vi phạm nguyên lý Twelve-Factor App (Config).
3. **Sử dụng `print()` thay cho Structured Logging**: Sử dụng lệnh print làm nghẽn luồng I/O và ghi trực tiếp key bảo mật ra stdout dạng plain text, gây khó khăn cho việc quản lý và tìm kiếm log trên các log aggregator (như Datadog, Grafana Loki).
4. **Thiếu Health Check Endpoints**: Không có các endpoint `/health` (liveness) và `/ready` (readiness) để nền tảng điều phối (orchestrator) như Railway, Render hoặc Kubernetes kiểm tra xem ứng dụng có đang hoạt động ổn định hay không để tự động khởi động lại.
5. **Gán cứng Host và Port cố định**: Host được đặt là `"localhost"` thay vì `"0.0.0.0"` (khiến container không nhận được traffic từ ngoài) và port `8000` bị cố định thay vì đọc từ biến môi trường `PORT`. `reload=True` cũng bật mặc định trong production gây tốn tài nguyên.

### Exercise 1.3: Comparison table

| Feature | Develop | Production | Why Important? |
|---|---|---|---|
| **Config** | Hardcode trực tiếp trong mã nguồn (`OPENAI_API_KEY = "sk-..."`) | Tải động qua Environment Variables bằng Pydantic Settings hoặc `os.getenv` | Tránh lộ lọt mã khóa bảo mật và cho phép chạy cùng một bản build (Docker image) trên nhiều môi trường khác nhau (dev, staging, prod) mà không cần sửa code. |
| **Health Check** | Không có endpoint để theo dõi sức khỏe ứng dụng | Có `/health` (Liveness) & `/ready` (Readiness) | Giúp nền tảng Cloud biết trạng thái container để tự động restart nếu app bị đơ/chết (Liveness) và điều hướng request (Readiness) để không bị lỗi 502/503 trong quá trình deploy (Zero-downtime deployment). |
| **Logging** | Dùng `print()` thủ công, dạng text tự do, in cả token nhạy cảm | Dùng `logging` chuẩn, dạng Structured JSON format, lọc bỏ thông tin nhạy cảm | Hỗ trợ parse logs tự động, tập trung log từ nhiều microservices dễ dàng và tìm kiếm nhanh chóng trên Elasticsearch/Loki. |
| **Shutdown** | Tắt đột ngột (abrupt/immediate kill) khiến kết nối bị đứt | Handle tín hiệu `SIGTERM`/`SIGINT` để graceful shutdown | Đảm bảo các request đang xử lý được hoàn thành và đóng an toàn các kết nối DB/Redis trước khi tiến trình kết thúc, tránh lỗi mất mát dữ liệu hoặc phản hồi lỗi về client. |

---

## Part 2: Docker

### Exercise 2.1: Dockerfile questions
1. **Base image**: `python:3.11`. Đây là base image chứa đầy đủ hệ điều hành Debian và bộ công cụ phát triển Python (kích thước lớn khoảng 1 GB).
2. **Working directory**: `/app`. Thư mục làm việc mặc định trong container, nơi tất cả các câu lệnh tiếp theo như `COPY`, `RUN` và `CMD` sẽ diễn ra.
3. **Tại sao COPY requirements.txt trước?**: Để tận dụng cơ chế Docker layer caching. Docker chỉ build lại các layer bên dưới nếu file nguồn thay đổi. Vì dependencies (`requirements.txt`) ít thay đổi hơn source code, việc copy và cài dependencies trước giúp tối ưu thời gian build trong các lần sau.
4. **CMD vs ENTRYPOINT khác nhau thế nào?**:
   - `CMD`: Định nghĩa câu lệnh mặc định hoặc đối số mặc định khi container chạy. Nó có thể dễ dàng bị ghi đè hoàn toàn khi chạy container bằng cách truyền lệnh mới ở cuối lệnh `docker run`.
   - `ENTRYPOINT`: Thiết lập ứng dụng/binary chính chạy cố định khi container khởi động. Các tham số truyền vào qua `docker run` hoặc `CMD` sẽ được nối tiếp vào sau câu lệnh ENTRYPOINT chứ không ghi đè nó.

### Exercise 2.3: Image size comparison
- **Develop (Single-stage)**: `1.66 GB` (1660 MB)
- **Production (Multi-stage)**: `236 MB`
- **Difference**: Giảm `85.8%` dung lượng.
- **Giải thích**:
  - Image Develop sử dụng base image `python:3.11` (full Debian) rất nặng và chứa nhiều dev tools không cần thiết cho chạy production.
  - Image Production sử dụng base image `python:3.11-slim` siêu nhẹ, đồng thời sử dụng thiết kế **Multi-stage build**:
    - *Stage 1 (Builder)*: Dùng để cài các package build cần thiết (gcc, headers), cài dependencies bằng tham số `--user` vào `/root/.local`.
    - *Stage 2 (Runtime)*: Chỉ copy thư mục chứa packages đã cài `/root/.local` sang stage runtime mới và sạch sẽ, loại bỏ toàn bộ compiler tools, cache tải về của pip và các file trung gian.

---

## Part 3: Cloud Deployment

### Exercise 3.1: Railway deployment
- **URL**: `https://railway.com/project/441f73c9-a72d-4e41-81ab-899ecd4314d2` 
---

## Part 4: API Security

### Exercise 4.1-4.3: Test results

#### Test API Key Authentication
1. **Khi không gửi API Key (hoặc thiếu header)**:
   ```json
   HTTP/1.1 401 Unauthorized
   Content-Type: application/json
   
   {
     "detail": "Missing API key. Include header: X-API-Key: <your-key>"
   }
   ```
2. **Khi gửi API Key sai**:
   ```json
   HTTP/1.1 403 Forbidden
   Content-Type: application/json
   
   {
     "detail": "Invalid API key."
   }
   ```
3. **Khi gửi API Key đúng**:
   ```json
   HTTP/1.1 200 OK
   Content-Type: application/json
   
   {
     "question": "What is Docker?",
     "answer": "Container là cách đóng gói app để chạy ở mọi nơi. Build once, run anywhere!"
   }
   ```

#### Test JWT Authentication (Advanced)
1. **Lấy Token**:
   ```bash
   curl -X POST http://localhost:8000/auth/token \
        -H "Content-Type: application/json" \
        -d '{"username": "student", "password": "demo123"}'
   ```
   **Output**:
   ```json
   {
     "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJzdHVkZW50Iiwicm9sZSI6InVzZXIiLCJpYXQiOjE3NDk4NzAwMDAsImV4cCI6MTc0OTg3MzYwMH0.signature...",
     "token_type": "bearer",
     "expires_in_minutes": 60
   }
   ```
2. **Gọi API bằng Token**:
   ```bash
   curl -H "Authorization: Bearer <token>" \
        -X POST http://localhost:8000/ask \
        -H "Content-Type: application/json" \
        -d '{"question": "what is docker?"}'
   ```
   **Output**:
   ```json
   {
     "question": "what is docker?",
     "answer": "Container là cách đóng gói app để chạy ở mọi nơi. Build once, run anywhere!",
     "usage": {
       "requests_remaining": 9,
       "budget_remaining_usd": 0.00015
     }
   }
   ```

#### Test Rate Limiting
- Khi gọi API vượt ngưỡng 10 requests/phút:
  ```json
  HTTP/1.1 429 Too Many Requests
  Content-Type: application/json
  Retry-After: 54
  
  {
    "detail": {
      "error": "Rate limit exceeded",
      "limit": 10,
      "window_seconds": 60,
      "retry_after_seconds": 54
    }
  }
  ```

### Exercise 4.4: Cost guard implementation
- **Giải pháp**:
  - Mỗi khi user gửi câu hỏi, ta ước lượng số lượng token đầu vào (ví dụ: `len(question.split()) * 2`).
  - Trước khi gọi LLM API thực tế, hàm `check_budget(user_id)` được gọi. Hàm này sẽ lấy lượng chi phí đã chi tiêu trong ngày của user từ cơ sở dữ liệu/Redis và cộng với ước lượng chi phí hiện tại. Nếu tổng vượt quá mức giới hạn hàng ngày hoặc hàng tháng của user (ví dụ: `$1/ngày` per user), hệ thống sẽ lập tức trả về lỗi `402 Payment Required` hoặc `503 Service Unavailable`, bảo vệ ứng dụng khỏi nguy cơ cạn kiệt ngân sách do bị spam.
  - Khi LLM API phản hồi thành công, số lượng token thực tế (input + output) được ghi nhận và tính toán chi phí chính xác dựa trên biểu giá model (ví dụ: `$0.15/1M input tokens`, `$0.60/1M output tokens`). Giá trị này được tích lũy vào Redis của ngày đó.

---

## Part 5: Scaling & Reliability

### Exercise 5.1-5.5: Implementation notes

1. **Liveness & Readiness Endpoints (Exercise 5.1)**:
   - **/health (Liveness)**: Trả về trạng thái hoạt động của container. Nền tảng cloud gọi định kỳ, nếu fail sẽ tự động giết và tạo container mới.
   - **/ready (Readiness)**: Kiểm tra khả năng kết nối tới Redis, Database hoặc trạng thái khởi chạy của mô hình. Nếu một dependency gặp sự cố, endpoint trả về 503 giúp Load Balancer gỡ bỏ instance đó ra khỏi phân phối traffic tạm thời cho đến khi kết nối phục hồi.
2. **Graceful Shutdown (Exercise 5.2)**:
   - Đăng ký bộ lắng nghe tín hiệu `SIGTERM` và `SIGINT`. Khi có tín hiệu shutdown từ platform, ứng dụng chuyển trạng thái `/ready` sang `False` (để Load Balancer ngừng route request mới), sau đó đếm số request đang xử lý (`_in_flight_requests`) và chờ tối đa 30 giây để các request này kết thúc trước khi tắt tiến trình.
3. **Stateless Design với Redis (Exercise 5.3 & 5.5)**:
   - Các cuộc hội thoại (conversation history), session id và dữ liệu rate limiting được lưu trữ tập trung trên Redis thay vì lưu trong bộ nhớ RAM của container. Nhờ đó, bất kỳ instance nào của agent chạy đằng sau Load Balancer đều có thể xử lý request tiếp theo của user mà không bị mất dấu ngữ cảnh cũ, cho phép scale ngang (horizontal scaling) lên nhiều instance cực kỳ dễ dàng.
4. **Nginx Load Balancer (Exercise 5.4)**:
   - Nginx cấu hình phân phối traffic dạng Load Balancing (ví dụ: dùng thuật toán round-robin) tới các container agent đang chạy song song. Khi chạy `docker compose up --scale agent=3`, Nginx sẽ phân bổ đều tải giúp hệ thống chịu tải tốt hơn và đảm bảo High Availability (nếu 1 container chết, 2 container còn lại vẫn phục vụ bình thường).
