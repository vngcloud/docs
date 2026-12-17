# Xem Usage & Cost

> Hướng dẫn Root, Admin, Viewer và Member theo dõi request, lỗi, token và chi phí của model (MaaS) và agent (Runtime) trên dashboard **Usage & Cost**.

---

## Điều kiện cần

- Đã đăng nhập với role **Root**, **Admin** hoặc **Viewer** để xem toàn bộ data của org
- Hoặc role **Member** để xem data của agent và API key do mình tạo

---

## Mở Usage & Cost

1. Vào **AI Platform Console** → sidebar → **Usage & Budget** → **Usage & Cost**
2. Dashboard mở ở tab **Usage**; range mặc định là **Past 1 month**, timezone **GMT+7**

![Usage & Cost — tab Usage](../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-usage-tab.png)

---

## Chọn Range thời gian

Range áp dụng cho **mọi widget của cả 2 tab**. Thanh trên cùng hiển thị preset đang chọn, khoảng thời gian đã resolve và timezone **GMT+7**.

| Nhóm preset | Preset |
|---|---|
| **Rolling** | Last 15 minutes · Last 1 hour · Last 6 hours · Last 24 hours · Last 7 days · Last 30 days · Last 90 days |
| **Calendar** | Today · Yesterday · This week · This month · Last month |
| **Custom** | Nhập From date và To date; validate To ≥ From, To ≤ hiện tại |

Quy tắc hiển thị:

| Quy tắc | Chi tiết |
|---|---|
| Retention (tab Usage) | Dữ liệu usage được giữ **90 ngày** — preset hoặc mốc vượt 90 ngày bị disable |
| Độ phân giải (tab Cost) | Cost tổng hợp **theo giờ** — range dưới 1 giờ bị disable |
| Bucket biểu đồ | Tự chọn theo range: ≤ 1 giờ → 1 phút · ≤ 6 giờ → 5 phút · ≤ 2 ngày → 1 giờ · ≤ 90 ngày → 1 ngày |
| **Data as of** | Mốc bản ghi usage/cost mới nhất đã vào nguồn tổng hợp; request sau mốc này chưa có trên trang |

Nhấn biểu tượng refresh để tải lại số liệu.

---

## Áp dụng Filter

Nhấn **Filter** để mở panel lọc. Filter áp dụng cho cả tab **Usage** và tab **Cost**.

| Filter | Kiểu chọn | Mô tả |
|---|---|---|
| **Provider** | Multi-select | Lọc theo nhà cung cấp model (OpenAI, Google, Anthropic, Z.ai, DeepSeek,...) |
| **Model** | Multi-select, phụ thuộc Provider | Chọn Provider thì danh sách Model chỉ còn model của provider đó; model đã chọn mà không thuộc provider mới sẽ tự bị bỏ. Nhãn mặc định là **All**; chỉ hiện **n / tổng** khi chọn một phần |
| **Agent** | Single select, có ô tìm | Gồm mục ghim **No agent** — request không gắn agent AgentBase nào (gọi trực tiếp hoặc app riêng của bạn) |
| **API key** | Single select, có ô tìm | Key **Disabled** hoặc đã xoá vẫn hiện khi còn usage trong range |

Quy tắc ghép filter:

- **Agent** và **API key** loại trừ nhau: chọn bên này thì dropdown bên kia bị disable kèm tooltip "Agent and API key can't be combined". Hệ thống không biết agent dùng key nào nên không suy luận chéo giữa hai filter này.
- **Provider** và **Model** ghép được với cả Agent lẫn API key.
- Chọn **Agent** → bảng **API keys** (tab Usage) và **Cost by API key** (tab Cost) ẩn kèm ghi chú. Chọn **API key** → bảng **Agents** và **Cost by agent** ẩn, Runtime cost không được tính.
- Nhấn **Clear filters** để bỏ toàn bộ filter và quay lại phạm vi **All**.

---

## Tab Usage — Request, lỗi và token

### 6 thẻ KPI

| Thẻ | Cách tính |
|---|---|
| **Total Requests** | Mọi request trong range, kể cả request hỏng. Là mẫu số của mọi tỉ lệ |
| **Success Rate** | Succeeded ÷ Total Requests. Succeeded = HTTP 1xx–3xx; status 0 (không có response) tính là hỏng |
| **Tokens Consumed** | Input (uncached) + Cache read + Output, chỉ cộng request thành công; dòng phụ ghi token trung bình trên mỗi request thành công |
| **Active Agents** | Số agent có ít nhất 1 request trong range — không tính **No agent** |
| **Client-side Errors** | (Rate limited + Access denied + Bad request) ÷ Total Requests — màu cam, lỗi do phía bạn |
| **Server-side Errors** | (Provider / gateway error + No response) ÷ Total Requests — màu đỏ, lỗi do MaaS hoặc provider |

### Requests over time

Biểu đồ cột xếp chồng theo thời gian, bucket tự chọn theo range. Chuyển chế độ hiển thị:

| Chế độ | Segment |
|---|---|
| **Outcome** | Succeeded · Client-side Errors · Server-side Errors |
| **Error group** | Rate limited · Access denied · Bad request · Provider / gateway error · No response |

Di chuột lên một cột để xem thời điểm, số request từng segment và tổng.

### Token breakdown

Thanh tỉ lệ + bảng **Type · Tokens · % tokens · Cost share (est.)** với 3 loại token:

- **Input (uncached)** — token đầu vào chưa qua cache
- **Cache read** — token đọc từ cache; là mục rời, **không** nằm trong Input
- **Output** — token sinh ra

Dòng cuối bảng là tổng, khớp với thẻ **Tokens Consumed**. Chân bảng ghi phần token đi qua **Token Plan** và ghi chú chênh lệch giữa % token và % cost.

### Errors by group

Bảng chia request hỏng thành các nhóm rời nhau theo HTTP status; Σ các nhóm = Failed requests = Total Requests − Succeeded.

| Nhóm | HTTP status | Phía xử lý | Ý nghĩa | Nên làm gì |
|---|---|---|---|---|
| **Rate limited** | 429 | Your side | Vượt rate limit — Platform limit của GreenNode hoặc limit gắn với key | Giãn request hoặc giảm concurrency; liên hệ hỗ trợ để nâng Platform limit |
| **Access denied** | 401 · 403 · 404 | Your side | API key không hợp lệ, hết hạn, bị disable hoặc không có quyền với model; gồm cả request bị guardrail của bạn chặn | Kiểm tra API key và quyền truy cập model |
| **Bad request** | 400 · 422 · 404 | Your side | Request sai: vượt context length, sai tham số, model không tồn tại | Sửa payload |
| **Provider / gateway error** | 500 · 501 · 502 · 503 · 504 | MaaS side | Provider hoặc gateway trả lỗi server | Retry with backoff — MaaS đang theo dõi |
| **No response** | 499 | MaaS side | Kết nối đóng trước khi có response | Retry; tăng client timeout |

Cột của bảng: **Group · HTTP status · Side · Requests · % of requests · % of failed · Meaning • what to do**.

- Bấm một dòng để bung chi tiết: từng mã HTTP con (ví dụ **Bad request** → 400 / 404 / 413 / 422) hoặc danh sách model lỗi (**Error requests by model**) với số request từng model.
- Khi có request bị policy guardrail của bạn chặn, bảng có thêm dòng **GUARDRAIL_BLOCKED** (400 · 403, Your side). Các request này cũng được tính trong **Access denied**.
- Dòng tổng ghi **Failed requests (Σ 5 groups)**, tổng theo phía (Your side / MaaS side) và số request đã thành công.

![Errors by group](../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-errors-by-group.png)

### Usage by Agent

Bảng tổng hợp usage và chi phí theo từng agent, sắp xếp mặc định theo **Total cost** giảm dần; bấm tiêu đề cột để đổi cách sắp xếp.

| Cột | Mô tả |
|---|---|
| **Agent** | Tên agent. Dòng **No agent (direct API)** = request gọi trực tiếp hoặc từ app riêng, không qua agent AgentBase |
| **Requests** | Số request trong range |
| **Tokens** | Tổng token đã dùng |
| **Errors client / server** | Số lỗi Client-side (cam) / Server-side (đỏ) |
| **MaaS cost** | Chi phí gọi model (VND) |
| **Runtime cost** | Chi phí compute của agent (VND); hiện **—** với dòng **No agent** hoặc khi Runtime bị loại |
| **Total cost** | MaaS cost + Runtime cost |
| **Last request** | Thời điểm request gần nhất của agent |

Dòng **No agent** nằm cuối bảng (in nghiêng, mờ) và cộng vào dòng **Total**. Agent chỉ phát sinh Runtime cost trong range vẫn hiện với **Requests = 0**, **Tokens = 0**.

### Usage by API Key

Bảng ngang hàng với bảng Agents, cùng cấu trúc nhưng bỏ cột Runtime vì Runtime không gắn với API key:

**API Key** (kèm badge **Active** / **Disabled**) · **Requests** · **Tokens** · **Errors client / server** · **MaaS cost** · **Last request**

![Usage by Agent và Usage by API Key](../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-usage-by-agent-apikey.png)

---

## Tab Cost — Chi phí và ngân sách

![Usage & Cost — tab Cost](../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-cost-tab.png)

### 3 thẻ KPI

| Thẻ | Mô tả |
|---|---|
| **Total cost** | MaaS cost + Runtime cost trong range và filter đang chọn; dòng phụ ghi **MaaS X + Runtime Y** |
| **Budget used** | % chi phí của chu kỳ billing hiện tại trên hạn mức tháng — **không** theo range hay filter |
| **Top cost driver** | Model tốn nhiều nhất, % của Total cost và số VND tương ứng |

{% hint style="info" %}
**Runtime** gắn với agent, không gắn với provider, model hay API key. Vì vậy Runtime chỉ được tính khi **Provider**, **Model** và **API key** đều = **All**. Khi lọc một trong ba, thẻ ghi `Runtime —` và Total cost = MaaS cost; mọi bảng chia nhỏ vẫn cộng ra đúng Total. Lọc **Agent** thì Runtime của agent đó vẫn được tính.
{% endhint %}

### Trạng thái thẻ Budget used

| Trạng thái | Hiển thị |
|---|---|
| Chưa đặt budget | **Not set** + nút **Set budget** |
| Dưới 80% | Màu xanh; ghi ngưỡng cảnh báo 80% và ngưỡng khoá 100% |
| 80–99% | Màu cam; ghi "Services lock at 100%", số VND còn lại và thời điểm dự kiến chạm 100% |
| Từ 100% | Màu đỏ; ghi "Budget reached — services locked": chặn mọi request MaaS và tắt agent runtime, kèm nút **Increase budget** |

### Budget banner

| Mức sử dụng | Banner |
|---|---|
| Dưới 80% | Không hiện |
| 80–99% | Banner vàng, **chỉ ở tab Usage** (tab Cost đã có thẻ Budget used) |
| Từ 100% | Banner đỏ ở **cả 2 tab** vì tài khoản đã bị khoá |

Banner lấy % và số tiền thật từ budget, kèm link **View Budget & Alert**.

### Cost over time

Biểu đồ cột xếp chồng theo provider, Runtime là series riêng. Chuyển **Day** / **Hour** để đổi độ phân giải; Σ mọi bucket = Total cost.

### Cost by provider

Thanh tỉ lệ + bảng **Provider · Tokens · Cost (VND) · % of total**. Có thêm dòng **Runtime (compute)** để Σ = Total cost.

### Cost by agent

Bảng **Agent · (mini bar MaaS/Runtime) · MaaS · Runtime · Total (VND) · %**, giảm dần theo Total. Có dòng **No agent (direct API)** với Runtime = **—**. Phần chi phí không gán được cho agent nào hiện thành dòng **Unattributed** thay vì để lệch.

### Cost by API key

Bảng **API key · (mini bar) · Tokens · MaaS cost (VND) · %**. Khi không lọc API key, Provider hay Model, bảng có thêm dòng **Runtime (compute) — not attributed to an API key** để Σ = Total cost; khi lọc, dòng này ẩn và Total = MaaS cost.

### Cost per model

Bảng **Model · Provider · Tokens · Cost (VND) · % of total · Cost / 1M tokens**, sort theo cost giảm dần.

- **Cost / 1M tokens** = MaaS cost ÷ (tokens ÷ 1,000,000), không gồm Runtime — dùng để so sánh giá giữa các model
- **% of total** tính trên Total cost, không trên Σ model; Runtime là dòng riêng

![Cost breakdown theo provider, agent và API key](../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-cost-breakdown.png)

### Đối chiếu Σ = Total

Mỗi bảng chia nhỏ có chip đối chiếu ở góc:

| Chip | Ý nghĩa |
|---|---|
| **✓ Σ = Total cost** | Bảng cộng ra đúng Total cost |
| **⚠ gap X VND** | Bảng lệch Total cost X VND — xem lại filter hoặc báo hỗ trợ |

Mọi số tiền là VND số nguyên, cộng trên số gốc và chỉ làm tròn khi hiển thị — Σ hiển thị có thể lệch **±1 VND** mà không phải lỗi.

---

## Phân quyền theo role

| Role | Dữ liệu xem được |
|---|---|
| **Root** | Toàn bộ data của org (mọi agent, provider, model, MaaS/Runtime) + truy cập **Budget & Alerts** |
| **Admin** | Toàn bộ data của org; không truy cập **Budget & Alerts** |
| **Viewer** | Toàn bộ data của org; không truy cập **Budget & Alerts** |
| **Member** | Chỉ agent và API key do mình tạo; dòng **No agent** chỉ đếm request không qua agent bằng key của mình; thẻ **Budget used** ghi "Not applicable to your role" |

---

## Kết quả

Sau khi chọn range và filter, cả tab **Usage** và tab **Cost** dùng cùng một phạm vi: KPI, biểu đồ và mọi bảng chia nhỏ đều cộng ra đúng Total cost, và bạn đối chiếu được số trên trang với hoá đơn hoặc với **Budget & Alerts**.

| Tôi muốn tiếp theo... | Đi đến |
|---|---|
| Đặt hạn mức ngân sách và nhận cảnh báo | [Cấu hình Budget & Alerts](budget-alert.md) |
| Tổng quan Usage & Budget | [Usage & Budget](README.md) |
