# Usage & Budget

**Usage & Budget** giúp bạn theo dõi mức tiêu thụ tài nguyên và kiểm soát ngân sách hàng tháng — gộp chung usage từ Agent (AgentBase) lẫn MaaS gọi trực tiếp, trong một nhóm menu duy nhất trên AI Platform Console.

---

## Tổng quan

**Usage & Budget** gồm hai trang chính:

| Trang | Mô tả | Quyền truy cập |
|---|---|---|
| **Usage & Cost** | Dashboard xem request, lỗi, token và chi phí theo agent, API key, provider, model — kèm bộ lọc và range thời gian dùng chung cho cả 2 tab | Root, Admin, Viewer, Member |
| **Budget & Alerts** | Đặt hạn mức ngân sách tháng (VND) và cấu hình cảnh báo tự động khi chi phí tiếp cận giới hạn | Chỉ Root |

---

## Tính năng chính

### Usage & Cost Dashboard

Dashboard tổng hợp usage và cost toàn org với bộ lọc đa chiều:

- **Global filters:** Provider → Model (phân cấp), Agent hoặc API Key (loại trừ nhau), Time Range — dùng chung cho cả 2 tab
- **Tab Usage:** 6 KPI (Total Requests, Success Rate, Tokens Consumed, Active Agents, Client-side Errors, Server-side Errors); Requests over time; Token Breakdown; **Cache hit rate** theo thời gian và theo model; **Errors by group** (5 nhóm theo HTTP status); bảng **Usage by Agent** và **Usage by API Key**
- **Tab Cost:** Total cost (MaaS + Runtime), Budget used, Top cost driver; Cost over time theo provider hoặc theo model; Cost by Provider, by Agent, by API Key, Cost per model — mọi bảng cộng ra đúng Total cost

### Budget & Alerts

Root đặt hạn mức ngân sách tháng bằng **VND** (cố định, không có tùy chọn currency khác). Khi chi phí đạt ngưỡng:

- **80%:** Gửi email cảnh báo đến Root + hiển thị banner vàng cố định trên **Tab Usage**
- **100%:** Gửi email cảnh báo + banner đỏ cố định trên **Tab Usage**

Budget tự động áp dụng lại cho tháng tiếp theo (always recurring) — không cần cấu hình lại mỗi tháng.

---

## Bắt đầu

| Tôi muốn... | Đi đến |
|---|---|
| Xem request, lỗi, token và chi phí | [Xem Usage & Cost](xem-usage-cost.md) |
| Đặt hạn mức ngân sách và cấu hình cảnh báo | [Cấu hình Budget & Alerts](budget-alert.md) |
