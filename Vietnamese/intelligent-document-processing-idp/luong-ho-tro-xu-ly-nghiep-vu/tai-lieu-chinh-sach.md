# Tài liệu chính sách

Tài liệu chính sách là "cơ sở tri thức" để AI đối chiếu: hợp đồng của từng bên mua bảo hiểm và quy tắc bảo hiểm. Tài liệu được OCR, tách theo điều khoản rồi lập chỉ mục. **Mọi kết luận ở tab Phân tích nghiệp vụ phải trích dẫn điều khoản gốc.**

| Loại                                   | Yêu cầu                                                                                                              |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Hợp đồng                               | Bắt buộc. Mỗi hồ sơ phải khớp số với một hợp đồng đã INDEXED trong quy trình; một quy trình có thể có nhiều hợp đồng |
| Quy tắc bảo hiểm (Tài liệu chính sách) | Nên có. Mỗi quy trình dùng một bộ quy tắc — bản được tải lên mới nhất                                                |

{% hint style="info" %}
**Thông tin:** Tài liệu chính sách gắn theo **mã quy trình** nên **dùng chung cho mọi phiên bản** của quy trình đó. Không cần tải lại khi tạo phiên bản mới.
{% endhint %}

## Danh sách tài liệu

<figure><img src="../../.gitbook/assets/Hinh-08-idp.jpg" alt=""><figcaption><p><em>Danh sách tài liệu chính sách</em></p></figcaption></figure>

* Bộ đếm **N/100 tài liệu** (tối đa 100 tài liệu mỗi quy trình).
* Cảnh báo **N hợp đồng trùng số**: rê chuột để xem số hợp đồng nào đang có nhiều tài liệu.
* Cột: Tài liệu, Loại tài liệu, Trạng thái, Số HĐ/Số quyết định, Người mua, Phiên bản, Hiệu lực.
* Trạng thái: **QUEUED** (chờ) → **INDEXING** (đang lập chỉ mục) → **INDEXED** (sẵn sàng) hoặc **FAILED** (lỗi). Trạng thái tự cập nhật.

## Tải tài liệu

1. Bấm **Tải tài liệu**.
2. Chọn **Loại tài liệu**: Hợp đồng (chọn riêng), hoặc kết hợp Tài liệu chính sách, Danh mục loại trừ, Danh mục thuốc & vật tư, Hướng dẫn thẩm định.
3. Với hợp đồng: nhập **Số hợp đồng** nếu muốn chỉ định. **Để trống** thì hệ thống tự đọc số hợp đồng sau OCR; giá trị nhập tay luôn được ưu tiên.
4. (Tuỳ chọn) nhập **Phiên bản**.
5. Kéo thả file: PDF, DOCX, XLSX, TXT; tối đa 50 MB/file, 100 MB mỗi lần tải.
6. Bấm **Tải lên & index**. Việc lập chỉ mục chạy nền.

<figure><img src="../../.gitbook/assets/Hinh-09-idp.jpg" alt=""><figcaption><p>Tải tài liệu chính sách</p></figcaption></figure>

{% hint style="warning" %}
**Lưu ý:** Nếu **số hợp đồng đã tồn tại**, hệ thống hỏi **Tiếp tục thay thế**: tài liệu cũ cùng số sẽ bị **xoá** trước khi lập chỉ mục tài liệu mới.
{% endhint %}

## Xem, lập chỉ mục lại, xoá

Menu **⋮** trên từng dòng:

* **Xem tài liệu** — xem file và thông tin trích xuất: Số hợp đồng, Bên mua bảo hiểm, Hiệu lực từ/đến, Ngày ký kết và **Danh sách quyền lợi & hạn mức** theo từng gói.
* **Index lại** — với tài liệu INDEXED hoặc FAILED.
* **Xoá** — xoá tài liệu và toàn bộ dữ liệu đã lập chỉ mục từ nó (không hoàn tác).

<figure><img src="../../.gitbook/assets/Hinh-10-idp.jpg" alt=""><figcaption><p>Xem tài liệu hợp đồng</p></figcaption></figure>

{% hint style="success" %}
**Mẹo:** **Tên thẻ gói** trong Danh sách quyền lợi & hạn mức (ví dụ `N1`) chính là **mã gói** cần điền vào `package_code` trong metadata ([Metadata và đẩy hồ sơ](metadata-va-day-ho-so.md)).
{% endhint %}
