## 1. Tính chi phí Mô hình A — Direct API DeepSeek Chat

### Dữ liệu

* Số hóa đơn: **10.000 hóa đơn/ngày**
* Input: **1.500 tokens/hóa đơn**
* Output: **500 tokens/hóa đơn**

Tổng token mỗi ngày:

**Input:**

[
10.000 \times 1.500 = 15.000.000
]

→ **15 triệu input tokens/ngày**

**Output:**

[
10.000 \times 500 = 5.000.000
]

→ **5 triệu output tokens/ngày**

### Chi phí Input

Mô hình A:

> $0.14 / 1M input tokens

[
15 \times 0.14 = $2.10
]

### Chi phí Output

> $0.28 / 1M output tokens

[
5 \times 0.28 = $1.40
]

### Tổng chi phí/ngày

[
2.10 + 1.40 = \boxed{$3.50/ngày}
]

### Chi phí/tháng

[
3.50 \times 30 = \boxed{$105/tháng}
]

---

## 2. Tính chi phí Mô hình B — OpenRouter + Gemini 2.5 Flash

Mô hình B:

* Input: **$0.075 / 1M tokens**
* Output: **$0.30 / 1M tokens**

### Chi phí Input

[
15 \times 0.075 = $1.125
]

### Chi phí Output

[
5 \times 0.30 = $1.50
]

### Tổng chi phí/ngày

[
1.125 + 1.50 = \boxed{$2.625/ngày}
]

### Chi phí/tháng

[
2.625 \times 30 = \boxed{$78.75/tháng}
]

### So sánh ban đầu

|                  | Mô hình A — DeepSeek | Mô hình B — OpenRouter/Gemini |
| ---------------- | -------------------: | ----------------------------: |
| Input/ngày       |                  15M |                           15M |
| Output/ngày      |                   5M |                            5M |
| Input cost       |                $2.10 |                        $1.125 |
| Output cost      |                $1.40 |                         $1.50 |
| **Tổng/ngày**    |            **$3.50** |                    **$2.625** |
| **Tổng/30 ngày** |          **$105.00** |                    **$78.75** |

Về **chi phí thuần**, B rẻ hơn:

[
105 - 78.75 = \boxed{$26.25/tháng}
]

Tỷ lệ tiết kiệm:

[
\frac{105-78.75}{105}\times100
= \boxed{25%}
]

---

# 3. Điều chỉnh chi phí Mô hình B do retry

Đề bài cho:

* API Aggregator có tỷ lệ lỗi/mất kết nối: **0.5%**
* Retry làm phát sinh thêm khoảng **5% tổng số input tokens/ngày**

Điểm quan trọng: đề bài chỉ nói **retry thêm 5% input tokens**, nên ta chỉ cộng thêm chi phí **input**. Không tự giả định thêm 5% output tokens.

### Input token phát sinh thêm

Input ban đầu:

[
15.000.000
]

Retry:

[
15.000.000 \times 5% = 750.000
]

→ Phát sinh thêm **750.000 input tokens/ngày**.

Tổng input sau retry:

[
15.000.000 + 750.000
= 15.750.000
]

hay:

[
15.75M\ tokens
]

### Chi phí Input sau retry

[
15.75 \times 0.075
= $1.18125
]

Chi phí output vẫn:

[
5 \times 0.30 = $1.50
]

### Tổng chi phí B sau retry

[
1.18125 + 1.50
= \boxed{$2.68125/ngày}
]

### Chi phí 30 ngày

[
2.68125 \times 30
= \boxed{$80.4375/tháng}
]

≈ **$80.44/tháng**

---

## 4. So sánh sau khi tính retry

|                    | A — Direct DeepSeek | B — OpenRouter/Gemini |
| ------------------ | ------------------: | --------------------: |
| Input tokens/ngày  |                 15M |                15.75M |
| Output tokens/ngày |                  5M |                    5M |
| Chi phí/ngày       |           **$3.50** |          **$2.68125** |
| Chi phí/30 ngày    |         **$105.00** |            **$80.44** |
| Chênh lệch         |                     |    **≈ $24.56/tháng** |

Ngay cả khi tính retry, B vẫn rẻ hơn:

[
105 - 80.4375 = \boxed{$24.5625/tháng}
]

Tương đương tiết kiệm khoảng:

[
\frac{105-80.4375}{105}\times100
\approx \boxed{23.4%}
]

### Kết luận về tài chính

> **Mô hình B vẫn có lợi thế về chi phí**, dù phải chịu thêm chi phí retry.

---

# 5. Phân tích phi tài chính

Không nên chọn mô hình chỉ dựa vào `$78.75 < $105`. Với hệ thống xử lý **10.000 hóa đơn/ngày**, các yếu tố kiến trúc rất quan trọng.

## 5.1. Vendor Lock-in

### Mô hình A — Direct API

Ứng dụng gọi trực tiếp DeepSeek:

```text
Application
     ↓
DeepSeek API
```

Ưu điểm:

* Kiến trúc đơn giản.
* Làm việc trực tiếp với vendor.
* Ít tầng trung gian.

Nhược điểm:

* Dễ phụ thuộc vào API, SDK và đặc tính của DeepSeek.
* Nếu sau này muốn chuyển sang Gemini/OpenAI/Claude, có thể phải thay đổi cấu hình hoặc integration layer.

### Mô hình B — OpenRouter

```text
Application
     ↓
OpenRouter
     ↓
Gemini / DeepSeek / Claude / ...
```

Ưu điểm lớn:

> **Một chuẩn API có thể giúp thử nghiệm và chuyển đổi nhiều model dễ hơn.**

Đặc biệt nếu ứng dụng sử dụng abstraction như **Spring AI `ChatModel`**, mức độ phụ thuộc provider càng thấp.

Tuy nhiên, cần lưu ý:

> OpenRouter tạo ra **một dạng vendor dependency mới** — dependency vào chính Aggregator.

Do đó Aggregator **giảm provider lock-in**, nhưng không có nghĩa là **zero lock-in**.

---

# 5.2. Latency

### Direct API

```text
Application ───────────────► DeepSeek
```

Có ít nhất một hop mạng chính.

→ Thông thường có lợi thế về **latency**.

### Aggregator

```text
Application
     ↓
OpenRouter
     ↓
Gemini
```

Có thêm một tầng trung gian.

→ Có thể tăng latency và thêm một điểm có khả năng xảy ra timeout.

Với hệ thống xử lý hóa đơn **batch/background**, latency có thể không quá quan trọng.

Nhưng nếu đây là:

```text
User upload invoice
       ↓
AI processing
       ↓
Chờ kết quả
       ↓
Hiển thị ngay
```

thì latency trở nên quan trọng hơn.

---

# 5.3. SLA và độ ổn định

Direct API:

```text
Application → Vendor
```

Dễ xác định:

* Ai chịu trách nhiệm API?
* SLA của ai?
* Rate limit của ai?
* Monitoring ở đâu?

Aggregator:

```text
Application
    ↓
Aggregator
    ↓
Model Provider
```

Có thêm một dependency.

Nếu một trong hai tầng gặp sự cố:

```text
OpenRouter ❌
       hoặc
Gemini ❌
```

request có thể thất bại.

Do đó với Production cần đánh giá:

* SLA.
* Rate limit.
* Timeout.
* Retry policy.
* Circuit breaker.
* Fallback model.
* Monitoring.
* Incident response.

---

# 6. Quyết định dưới góc độ Solution Engineer

### Nếu ưu tiên chi phí + khả năng thử nghiệm nhiều model

→ **Chọn B — OpenRouter + Gemini**

Đặc biệt phù hợp khi:

* Cần thử nghiệm nhiều model.
* Muốn giảm chi phí input.
* Muốn dễ dàng thay đổi model.
* Hệ thống xử lý batch nên latency không quá nghiêm ngặt.

### Nếu ưu tiên Production ổn định và latency

→ **Có xu hướng chọn A — Direct API**

Đặc biệt khi:

* Model đã được lựa chọn và ổn định.
* Có SLA/hợp đồng trực tiếp với vendor.
* Request cần latency thấp.
* Hệ thống có yêu cầu vận hành nghiêm ngặt.

---

# 7. Kiến trúc tôi đề xuất cho hệ thống R-Logistics

Không nên để Controller gọi trực tiếp OpenRouter hoặc DeepSeek.

Nên thiết kế:

```text
┌──────────────────────┐
│ Invoice Controller   │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Invoice AI Service   │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Spring AI ChatModel  │
└──────────┬───────────┘
           ↓
      Configuration
       /           \
   Direct API    OpenRouter
   DeepSeek       Gemini
```

Khi đó có thể chuyển:

```properties
spring.profiles.active=cloud
```

hoặc thay đổi model/provider bằng configuration mà **không phải sửa business logic**.

Đồng thời nên bổ sung:

* **Timeout**
* **Retry có giới hạn**
* **Exponential backoff**
* **Circuit breaker**
* **Usage/token logging**
* **Rate limiting**
* **Monitoring chi phí**
* **Fallback model** nếu nghiệp vụ cho phép.

---

## Đáp án ngắn gọn để học/thi

> **A:** $3.50/ngày → **$105/tháng**.

> **B:** $2.625/ngày → **$78.75/tháng**.

> Retry thêm 5% input:

[
15M \times 5%=0.75M
]

[
15.75M\times$0.075/M=$1.18125
]

[
B=$1.18125+$1.50
=\boxed{$2.68125/ngày}
]

→ **$80.44/tháng**.

**Kết luận:** B vẫn rẻ hơn khoảng **23.4%** sau retry. Tuy nhiên, lựa chọn Production phải cân nhắc thêm **vendor lock-in, latency, SLA, độ ổn định và khả năng fallback**. Nếu cần ổn định/latency tối đa và đã chốt model → **Direct API**; nếu cần linh hoạt, thử nghiệm nhiều model và tối ưu chi phí → **Aggregator**.
