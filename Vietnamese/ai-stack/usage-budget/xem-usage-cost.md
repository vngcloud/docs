# Xem Usage & Cost

> Hướng dẫn Root, Admin, Viewer và Member theo dõi request, lỗi, token và chi phí của model (MaaS) và agent (Runtime) trên dashboard **Usage & Cost**.

---

## Điều kiện cần

- Đã đăng nhập với role **Root**, **Admin**, **Viewer** hoặc **Member**

---

## Mở Usage & Cost

1. Vào **AI Platform Console** → sidebar → **Usage & Budget** → **Usage & Cost**
2. Dashboard mở ở tab **Usage**; range mặc định là **Past 1 month**, timezone **GMT+7**

<figure><img src="../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-usage-tab.png" alt="Usage & Cost — tab Usage"><figcaption><p>Hình ảnh demo</p></figcaption></figure>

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

Biểu đồ cột xếp chồng theo thời gian, bucket tự chọn theo range; chuyển **Daily** / **Hourly** để đổi độ phân giải. Chuyển chế độ hiển thị:

| Chế độ | Segment |
|---|---|
| **Outcome** | Succeeded · Client-side Errors · Server-side Errors |
| **Error group** | Rate limited · Access denied · Bad request · Provider / gateway error · No response |

Di chuột lên một cột để xem thời điểm, số request từng segment và tổng.

### Token breakdown

Số lớn **Cache hit rate** cho biết bao nhiêu phần trăm input token được phục vụ từ cache. Bên dưới là thanh tỉ lệ + bảng **Type · Tokens · % tokens · Cost share (est.)** với 3 loại token:

- **Input (uncached)** — token đầu vào chưa qua cache
- **Cache read** — token đọc từ cache; là mục rời, **không** nằm trong Input. Dòng phụ ghi `cache hit rate X% of input`
- **Output** — token sinh ra

Dòng cuối bảng là tổng, khớp với thẻ **Tokens Consumed**. Chân bảng ghi phần token đi qua **Token Plan** và ghi chú chênh lệch giữa % token và % cost.

### Cache hit rate

Cache hit rate giúp bạn biết prompt caching có hiệu quả không, vì sao chi phí của các model khác nhau và nên tối ưu prompt của model nào trước. Công thức áp dụng cho Token breakdown, từng điểm trên biểu đồ và từng model:

```text
Cache hit rate (%) = Cache read ÷ (Input (uncached) + Cache read) × 100
```

- Token được cộng trên cả range rồi mới chia, không lấy trung bình phần trăm của từng ngày. Ví dụ ngày A có 100 input token và 90 token từ cache, ngày B có 900 input token và 90 token từ cache: cache hit rate là 180 ÷ 1.000 = 18%
- Output token và token ghi vào cache (cache write) không được tính
- Range không có input token hiện **—**; có input nhưng không trúng cache lần nào hiện **0.0%**

Chuyển chế độ hiển thị:

| Chế độ | Nội dung |
|---|---|
| **Over time** | Biểu đồ đường, mỗi điểm là cache hit rate của một bucket. Bucket không có input được để trống. Di chuột để xem cache hit rate và số input token |
| **By model** | Bảng **Model · Input tokens · Cache read · Cache hit rate**; tên provider nằm dưới tên model |

Các đường trên biểu đồ **Over time** thay đổi theo filter:

| Filter | Đường hiển thị |
|---|---|
| Không lọc Provider và Model | **All models** và 4 model có nhiều input token nhất |
| Lọc **Provider** | Provider đã chọn và tối đa 10 model có nhiều input token nhất của provider đó |
| Lọc **Model** | Model đã chọn, kèm **All models** làm mốc so sánh |

Bảng **By model** cho biết model nào đang tận dụng cache tốt và model nào còn tốn chi phí cho input lặp lại:

<figure><img src="../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-cache-hit-by-model.png" alt="Bảng Cache hit rate theo model"><figcaption><p>Hình ảnh demo</p></figcaption></figure>

Bảng hiện 10 model đầu, nhấn **View all N models** để xem đủ. Sắp xếp theo **Input volume** (mặc định) hoặc **Lowest hit rate first** để tìm model cần tối ưu trước. Dòng **All models** ở cuối khớp với số trong Token breakdown, có chip **✓ Σ = KPI**.

{% hint style="info" %}
Bucket có ít request thường làm cache hit rate dao động mạnh. Hãy xem số input token trong tooltip trước khi kết luận. Cách tăng tỉ lệ này: xem [Prompt caching](../model-as-a-service/features/prompt-caching.md).
{% endhint %}

### Errors by group

Bảng chia request hỏng thành các nhóm rời nhau theo HTTP status; Σ các nhóm = Failed requests = Total Requests − Succeeded.

| Nhóm | HTTP status | Phía xử lý | Ý nghĩa | Nên làm gì |
|---|---|---|---|---|
| **Rate limited** | 429 | Your side | Vượt rate limit — Platform limit của GreenNode hoặc limit trong policy của API key | Giãn request hoặc giảm concurrency; tăng limit trong [policy](../agent-base/protect-govern/rate-limit.md) nếu còn thấp hơn Platform limit; liên hệ hỗ trợ để nâng Platform limit |
| **Access denied** | 401 · 403 · 404 | Your side | API key không hợp lệ, hết hạn, bị disable hoặc không có quyền với model (model chưa bật hoặc không có trong policy của key); gồm cả request bị guardrail của bạn chặn | Kiểm tra API key và quyền truy cập model |
| **Bad request** | 400 · 422 · 404 | Your side | Request sai: vượt context length, sai tham số, model không tồn tại | Sửa payload |
| **Provider / gateway error** | 500 · 501 · 502 · 503 · 504 | MaaS side | Provider hoặc gateway trả lỗi server | Retry with backoff — MaaS đang theo dõi |
| **No response** | 499 | MaaS side | Kết nối đóng trước khi có response | Retry; tăng client timeout |

Cột của bảng: **Group · HTTP status · Side · Requests · % of requests · % of failed · Meaning • what to do**.

- Bấm một dòng để bung chi tiết: từng mã HTTP con (ví dụ **Bad request** → 400 / 404 / 413 / 422) hoặc danh sách model lỗi (**Error requests by model**) với số request từng model.
- Khi có request bị policy guardrail của bạn chặn, bảng có thêm dòng **GUARDRAIL_BLOCKED** (400 · 403, Your side). Các request này cũng được tính trong **Access denied**.
- Dòng tổng ghi **Failed requests (Σ 5 groups)**, tổng theo phía (Your side / MaaS side) và số request đã thành công.

<figure><img src="../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-errors-by-group.png" alt="Errors by group"><figcaption><p>Hình ảnh demo</p></figcaption></figure>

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

<figure><img src="../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-usage-by-agent-apikey.png" alt="Usage by Agent và Usage by API Key"><figcaption><p>Hình ảnh demo</p></figcaption></figure>

---

## Tab Cost — Chi phí và ngân sách

<figure><img src="../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-cost-tab.png" alt="Usage & Cost — tab Cost"><figcaption><p>Hình ảnh demo</p></figcaption></figure>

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
| Không giới hạn chi tiêu | **Unlimited**; ghi số VND đã dùng và "No spending limit" |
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

Biểu đồ này giúp bạn thấy ngày nào chi phí tăng và provider hoặc model nào gây ra, mà không phải đối chiếu từng bảng. Các cột xếp chồng theo thời gian, Runtime là series riêng. Chuyển **Daily** / **Hourly** để đổi độ phân giải; Σ mọi bucket = Total cost.

Chuyển **By provider** / **By model** để đổi cách chia chi phí. Biểu đồ và bảng bên dưới đổi cùng lúc; range, filter và Total cost giữ nguyên:

| Chế độ | Biểu đồ | Bảng bên dưới |
|---|---|---|
| **By provider** (mặc định) | Xếp chồng theo provider | **Provider · Models · Cost · % of total** |
| **By model** | 10 model có chi phí cao nhất, các model còn lại gộp thành **Other models (n)** | **Model · Provider · Cost · % of total** |

Khi xem **By model**:

- Có từ 10 model trở xuống thì mỗi model là một series, không có **Other models**
- Nhấn **View all N models** để bảng liệt kê đủ model; biểu đồ vẫn giữ nhóm **Other models (n)**
- Model có request nhưng không phát sinh chi phí sẽ không xuất hiện
- Hai biến thể cùng tên được phân biệt bằng hậu tố **(Self-hosted)** và **(Third-party)**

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

<figure><img src="../../.gitbook/assets/Agentbase-image/ai-stack-usage-cost-cost-breakdown.png" alt="Cost breakdown theo provider, agent và API key"><figcaption><p>Hình ảnh demo</p></figcaption></figure>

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

---

## Kết quả

Sau khi chọn range và filter, cả tab **Usage** và tab **Cost** dùng cùng một phạm vi: KPI, biểu đồ và mọi bảng chia nhỏ đều cộng ra đúng Total cost, và bạn đối chiếu được số trên trang với hoá đơn hoặc với **Budget & Alerts**.

| Tôi muốn tiếp theo... | Đi đến |
|---|---|
| Đặt hạn mức ngân sách và nhận cảnh báo | [Cấu hình Budget & Alerts](budget-alert.md) |
| Tổng quan Usage & Budget | [Usage & Budget](README.md) |
