# Metadata và đẩy hồ sơ

## Metadata: cấu trúc và cách điền

Metadata là **một object JSON** gửi kèm hồ sơ lúc đẩy vào quy trình, được chuyển **nguyên vẹn** sang bước Phân tích nghiệp vụ. Metadata **không** dùng cho bước Tóm tắt hồ sơ và **không** dùng cho script API tra cứu.

### Khung mặc định

Khi mở **Tải tập tin** từ quy trình đã bật Phân tích nghiệp vụ, tab Metadata điền sẵn:

```json
{
  "insured_person": {
    "contract_number": null,
    "package_code": "",
    "effective_date": null,
    "package_name": ""
  },
  "benefits": null
}
```

### Các trường

`insured_person` — người được bảo hiểm:

| Trường            | Bắt buộc? | Ý nghĩa và cách điền                                                                                                                                                                         |
| ----------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| contract\_number  | Nên có    | Số hợp đồng. Phải trùng số hợp đồng của một tài liệu Hợp đồng đã INDEXED trong quy trình (xem cột Số HĐ hoặc mục Xem tài liệu). Để null thì AI đọc số trên Giấy yêu cầu bồi thường.          |
| package\_code     | Nên có    | Mã gói quyền lợi. Điền đúng tên thẻ gói trong Danh sách quyền lợi & hạn mức của hợp đồng (ví dụ N1). So khớp không phân biệt hoa/thường.                                                     |
| package\_name     | Tuỳ chọn  | Tên gói. Khi package\_code không khớp, AI dùng tên này để đoán gói. Không đoán được thì AI dùng gói đầu tiên và gắn cảnh báo.                                                                |
| effective\_date   | Nên có    | Ngày bắt đầu tham gia bảo hiểm của người này, định dạng dd/mm/yyyy (hoặc yyyyMMdd). Dùng để tính thời gian chờ. Để null thì dùng ngày hiệu lực của hợp đồng.                                 |
| contract\_history | Tuỳ chọn  | Mảng lịch sử hợp đồng (mỗi phần tử có effective\_date). AI lấy ngày hiệu lực sớm nhất làm ngày tham gia, để người gia hạn liên tục không phải chờ lại từ đầu. Đặt bên trong insured\_person. |

`benefits` — hạn mức còn lại theo hệ thống core (tuỳ chọn):

| Trường                              | Ý nghĩa                                                   |
| ----------------------------------- | --------------------------------------------------------- |
| benefit\_code                       | Mã quyền lợi theo hệ thống core                           |
| benefit\_name                       | Tên quyền lợi (giúp AI ghép với quyền lợi trong hợp đồng) |
| annual\_amount\_limit               | Hạn mức tiền/năm                                          |
| remaining\_annual\_amount\_limit    | Hạn mức tiền/năm còn lại — AI dùng số này, không tự trừ   |
| daily\_occurrence\_limit            | Số lần tối đa/ngày (0 = không giới hạn)                   |
| remaining\_daily\_occurrence\_limit | Số lần còn lại                                            |
| copayment\_rate, waiting\_period    | Tỷ lệ đồng chi trả, thời gian chờ                         |

Để `benefits` là `null` khi chưa có dữ liệu: AI coi như **chưa biết hạn mức đã dùng** và áp hạn mức đầy đủ theo hợp đồng.

{% hint style="info" %}
**Thông tin:** Các khoá khác ngoài danh sách trên được bỏ qua, không gây lỗi.
{% endhint %}

### Ví dụ

**Tối thiểu** — chỉ chỉ định hợp đồng và gói:

```json
{
  "insured_person": {
    "contract_number": "P-26/ABC/XYZ/0001/000001",
    "package_code": "N1",
    "effective_date": "01/01/2026",
    "package_name": "Gói N1"
  },
  "benefits": null
}
```

**Đầy đủ** — kèm lịch sử hợp đồng và hạn mức còn lại (dữ liệu giả lập):

```json
{
  "insured_person": {
    "contract_number": "P-26/ABC/XYZ/0001/000001",
    "package_code": "N1",
    "package_name": "Gói N1",
    "effective_date": "01/01/2026",
    "contract_history": [
      {
        "contract_number": "P-25/ABC/XYZ/0001/000001",
        "effective_date": "01/01/2025"
      }
    ]
  },
  "benefits": [
    {
      "benefit_code": "69.0202.0000",
      "benefit_name": "Điều trị ngoại trú",
      "annual_amount_limit": 20000000,
      "remaining_annual_amount_limit": 18500000,
      "daily_occurrence_limit": 1,
      "remaining_daily_occurrence_limit": 1,
      "copayment_rate": 20,
      "waiting_period": 30
    }
  ]
}
```

### Kiểm tra trước khi đẩy hồ sơ

* `contract_number` trùng số hợp đồng của một tài liệu Hợp đồng **INDEXED** trong **chính quy trình này**
* `package_code` trùng tên thẻ gói trong Danh sách quyền lợi & hạn mức của hợp đồng đó
* `effective_date` đúng định dạng `dd/mm/yyyy`
* JSON hợp lệ, gốc là **object** (không phải mảng)
* Phiên bản quy trình đang hoạt động **tắt API tra cứu** (nếu muốn AI dùng metadata)

## Đẩy hồ sơ có metadata vào quy trình

| Cách                          | Có ô Metadata?          | Ghi chú                                    |
| ----------------------------- | ----------------------- | ------------------------------------------ |
| Quản lý yêu cầu → Tải tập tin | Có — Tab Metadata riêng | Cách khuyến nghị khi kiểm thử trên công cụ |
| Bộ trích xuất → Quy trình     | Qua ô Extra params      | Bọc metadata trong khoá "metadata"         |
| API POST /api/v2/ingest       | Có — Trường metadata    | Dùng cho hệ thống tích hợp                 |
| Chặng Kiểm thử của quy trình  | Không                   | Không nhập được metadata                   |
| Nguồn dữ liệu S3 / Email      | Không                   | Không gửi kèm metadata                     |

### Quản lý yêu cầu → Tải tập tin (khuyến nghị)

1. Vào **Quy trình**, bấm **⋮** ở quy trình cần dùng → **Quản lý yêu cầu**. (Phải mở từ đúng quy trình để tab Metadata được điền sẵn khung mặc định.)
2. Bấm **Tải tập tin**.
3. Chọn **API Keys**, chọn loại tệp (**Ảnh / PDF / PDF + Image / ZIP**) và kéo thả bộ hồ sơ.
4. Mở **Dữ liệu bổ sung (Tuỳ chọn)**. Mục này có 2 tab:
   * **Extra params** — dữ liệu bổ sung dùng cho script kiểm tra quy tắc; để trống nếu không dùng.
   * **Metadata** — dữ liệu cho bước Phân tích nghiệp vụ.

<figure><img src="../../.gitbook/assets/Hinh-11-idp.jpg" alt=""><figcaption><p>Dữ liệu bổ sung — tab Extra params</p></figcaption></figure>

5. Chọn tab **Metadata**, điền theo phần **Metadata: cấu trúc và cách điền** ở chế độ **JSON**…

<figure><img src="../../.gitbook/assets/Hinh-12.jpg" alt=""><figcaption><p>Tab Metadata — chế độ JSON</p></figcaption></figure>

…hoặc chuyển sang **Khóa–Giá trị** để điền từng trường: chọn kiểu (Object, String, Number, Null…), **Thêm trường**, **Thêm object**.

<figure><img src="../../.gitbook/assets/Hinh-13-idp.jpg" alt=""><figcaption><p>Tab Metadata — chế độ Khóa–Giá trị</p></figcaption></figure>

6. Đầu mục hiện nhãn **Metadata · N trường**. Nếu JSON sai, nhãn đổi thành **Dữ liệu bổ sung đang có lỗi** và nút tải lên bị khoá. Các lỗi thường gặp: JSON không đúng định dạng, Gốc JSON phải là một object.
7. Bấm **Tải tập tin**. Hệ thống mở ngay trang chi tiết hồ sơ để theo dõi.

{% hint style="warning" %}
**Lưu ý:** Metadata **không sửa được sau khi đã gửi**. Muốn đổi metadata, hãy đẩy lại hồ sơ.
{% endhint %}

### Bộ trích xuất → Quy trình

**Đường dẫn:** Bộ trích xuất → **Quy trình** → chọn API KEY và Quy trình → tải tệp → ô **Extra params (Tuỳ chọn)**.

Ô này không có tab Metadata riêng. Bọc metadata trong khoá `"metadata"`:

```json
{
  "metadata": {
    "insured_person": {
      "contract_number": "P-26/ABC/XYZ/0001/000001",
      "package_code": "N1",
      "effective_date": "01/01/2026"
    },
    "benefits": null
  }
}
```

<figure><img src="../../.gitbook/assets/Hinh-14-idp.jpg" alt=""><figcaption><p>Bộ trích xuất — ô Extra params</p></figcaption></figure>

### Qua API

Gửi `multipart/form-data` tới `POST /api/v2/ingest` với header `API-KEY`:

| Trường form    | Ý nghĩa                                                        |
| -------------- | -------------------------------------------------------------- |
| workflow\_code | Mã quy trình (dạng WF…)                                        |
| file\_type     | IMAGE, PDF, MIXED hoặc ZIP                                     |
| file           | Tệp hồ sơ (lặp lại cho nhiều tệp)                              |
| metadata       | Chuỗi JSON object như phần **Metadata: cấu trúc và cách điền** |
| extra\_params  | (Tuỳ chọn) chuỗi JSON cho script kiểm tra                      |

```bash
curl -X POST "https://<địa-chỉ-IDP>/api/v2/ingest" \
  -H "API-KEY: $IDP_API_KEY" \
  -F "workflow_code=WF00000025" \
  -F "file_type=PDF" \
  -F "file=@ho_so_boi_thuong.pdf" \
  --form-string 'metadata={"insured_person":{"contract_number":"P-26/ABC/XYZ/0001/000001","package_code":"N1","effective_date":"01/01/2026"},"benefits":null}'
```

{% hint style="warning" %}
**Lưu ý:** Qua API, metadata **không hợp lệ** (JSON sai, là mảng, hoặc object rỗng) bị **bỏ qua mà không báo lỗi**. Hãy kiểm tra JSON trước khi gửi.
{% endhint %}
