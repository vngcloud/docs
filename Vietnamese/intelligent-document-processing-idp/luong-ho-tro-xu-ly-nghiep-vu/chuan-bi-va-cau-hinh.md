# Chuẩn bị và cấu hình

## Chuẩn bị trước khi cấu hình

| Hạng mục                     | Yêu cầu                                                                                                                                            |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mô hình AI                   | Đã bật các mô hình chứng từ bảo hiểm cần dùng (Giấy yêu cầu bồi thường, Hoá đơn VAT, Đơn thuốc, Bảng kê chi phí, Giấy ra viện…)                    |
| Quy trình                    | Đã có quy trình ở trạng thái BẢN NHÁP để chỉnh sửa (chỉ bản nháp mới sửa được cấu hình)                                                            |
| Hợp đồng và quy tắc bảo hiểm | Bắt buộc tải hợp đồng của từng bên mua bảo hiểm vào quy trình và chờ INDEXED; nên tải thêm quy tắc bảo hiểm áp dụng. File PDF/DOCX/XLSX/TXT        |
| Dữ liệu người được bảo hiểm  | Một trong hai: API tra cứu của hệ thống core bảo hiểm, hoặc metadata gửi kèm khi đẩy hồ sơ (xem [Metadata và đẩy hồ sơ](metadata-va-day-ho-so.md)) |
| API Key                      | Để đẩy hồ sơ từ giao diện hoặc qua API                                                                                                             |

{% hint style="warning" %}
**Lưu ý:** Trong mô hình **Giấy yêu cầu bồi thường** nên bật trích xuất **số hợp đồng**: đây là nguồn dự phòng để tìm hợp đồng khi không có API tra cứu và không có metadata.
{% endhint %}

## Cấu hình chặng Phân tích nghiệp vụ

**Đường dẫn:** Quy trình → mở quy trình (bản nháp) → chặng **Phân tích nghiệp vụ**

<figure><img src="../../.gitbook/assets/Hinh-02-idp.jpg" alt=""><figcaption><p>Chặng Phân tích nghiệp vụ</p></figcaption></figure>



### Loại nghiệp vụ

| Lựa chọn                                | Tác dụng                                                                                           |
| --------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Không chọn                              | Ẩn toàn bộ cấu hình bên dưới, tắt cả 2 tính năng AI                                                |
| Claim bảo hiểm sức khoẻ (health\_claim) | Bật được Tóm tắt hồ sơ và Phân tích nghiệp vụ; hồ sơ được phân loại theo luồng chứng từ y tế (ICD) |

{% hint style="info" %}
**Thông tin:** Loại nghiệp vụ được **chốt cho từng hồ sơ tại thời điểm tiếp nhận**. Đổi loại nghiệp vụ không ảnh hưởng hồ sơ đã gửi.
{% endhint %}

### Tính năng AI áp dụng (BETA)

* **Tóm tắt hồ sơ bảo hiểm** — bật để có Thông tin claim bảo hiểm trong tab Phân tích nghiệp vụ của hồ sơ.
* **Phân tích nghiệp vụ** — bật để chạy bước đối chiếu với hợp đồng/quy tắc. Khi tắt, quy trình bỏ qua bước phân tích và không hiện tab Phân tích nghiệp vụ; cấu hình cũ vẫn được giữ.

Hai tính năng bật/tắt độc lập với nhau.

### API tra cứu dữ liệu nghiệp vụ (tuỳ chọn)

Dùng khi doanh nghiệp có hệ thống core bảo hiểm cung cấp API tra **thông tin người được bảo hiểm, quyền lợi và hạn mức còn lại**. Bật công tắc **API tra cứu dữ liệu nghiệp vụ** rồi khai báo:

| Trường                           | Ý nghĩa                                                                                          |
| -------------------------------- | ------------------------------------------------------------------------------------------------ |
| Endpoint \*                      | Địa chỉ API (http/https)                                                                         |
| Phương thức \*                   | Chỉ hỗ trợ POST                                                                                  |
| Xác thực                         | Không xác thực / API Key / Bearer Token / Basic Auth / OAuth2 (Client Credentials hoặc Password) |
| Header API key / Giá trị API key | Với kiểu API Key (mặc định header x-api-key)                                                     |
| Timeout (ms)                     | 1.000 – 60.000 ms; để trống dùng 8.000 ms                                                        |

<figure><img src="../../.gitbook/assets/Hinh-03-IDP.jpg" alt=""><figcaption><p>API tra cứu dữ liệu nghiệp vụ</p></figcaption></figure>

Mở **Cấu hình chuyển đổi và chạy thử** để khai báo cách gọi API:

1. **Documents mẫu** — mảng JSON mô phỏng chứng từ đã OCR (mỗi phần tử có `doc_type`, `values`…), dùng khi chạy thử.
2. **Script chuyển đổi request** — hàm `run(documents)` (TypeScript) nhận danh sách chứng từ đã OCR và trả về **body gửi lên API**. Script mẫu lấy họ tên, ngày sinh, số CCCD từ Giấy yêu cầu bồi thường và ngày khám sớm nhất từ các chứng từ y tế. Script chạy tối đa 3 giây.
3. **Script chuẩn hoá response** (tuỳ chọn, bật bằng công tắc) — nhận `{ code, body }`, trả `{ is_success, error_message }` để tự quyết định khi nào coi là gọi lỗi (ví dụ HTTP 200 nhưng body báo lỗi). Khi tắt: HTTP 200/201/202 là thành công.

<figure><img src="../../.gitbook/assets/Hinh-04.jpg" alt=""><figcaption><p>Documents mẫu và script chuyển đổi request</p></figcaption></figure>

{% hint style="warning" %}
**Lưu ý:** Script chuyển đổi request **chỉ nhận dữ liệu OCR**, không nhận metadata gửi kèm hồ sơ.
{% endhint %}

4. **Ánh xạ response** — đưa phản hồi của API về **schema chuẩn tiếng Anh cố định** mà AI hiểu:
   * **Object gốc của response**: khoá bọc ngoài cần bỏ, ví dụ `data`. Để trống nếu dùng cả response.
   * **3 nhóm nguồn**: object người được bảo hiểm → `insured_person`; mảng quyền lợi → `benefits[]`; mảng lịch sử tham gia → `contract_history[]`.
   * Từng **trường lá**: nhập tên trường trong response của khách hàng tương ứng với trường chuẩn (ví dụ `so_hd` → `insured_person.contract_number`). **Để trống** nghĩa là trường trong response có cùng tên với trường chuẩn.
   * Tên trường chỉ gồm chữ, số, dấu gạch dưới; không bắt đầu bằng số; không trùng trong cùng nhóm.

<figure><img src="../../.gitbook/assets/Hinh-05-idp.jpg" alt=""><figcaption><p>Ánh xạ response </p></figcaption></figure>

5. **Chạy thử** — biến đổi Documents mẫu, **gọi thật** tới API của khách hàng và hiển thị: trạng thái HTTP, thời gian, kết quả script request/response và **Response đã chuẩn hoá** (`insured_person`, `benefits`, `contract_history`). Response gốc của khách hàng không hiển thị.

<figure><img src="../../.gitbook/assets/Hinh-06-IDP.jpg" alt=""><figcaption><p>Nút Chạy thử </p></figcaption></figure>

{% hint style="warning" %}
**Lưu ý:** Nếu API tra cứu đang **bật** mà khi chạy thật bị lỗi hoặc không trả về người được bảo hiểm, hồ sơ chuyển sang **Chờ thông tin người được bảo hiểm** và **AI chưa phân tích** (xem [Đọc kết quả phân tích](doc-ket-qua-phan-tich.md)). Khi API tra cứu bật và trả dữ liệu thành công, AI dùng dữ liệu đó và **bỏ qua metadata**.
{% endhint %}

### Giới hạn thời gian

**Đường dẫn:** chặng **Thông tin chung** → **Cấu hình nâng cao** (biểu tượng ⚙)

<figure><img src="../../.gitbook/assets/Hinh-07-idp.jpg" alt=""><figcaption><p>Cấu hình nâng cao</p></figcaption></figure>

| Tham số                                | Ý nghĩa với Business analytics                                                                                              |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Số ngày tối đa chờ phân tích nghiệp vụ | Thời gian chờ AI trả kết quả, và thời gian bước phân tích lỗi chờ người bấm Chạy lại. 0 = không giới hạn; để trống = 3 ngày |
| Số ngày tối đa                         | Hạn xử lý toàn bộ hồ sơ, tính từ lúc quy trình bắt đầu. Quá hạn thì hồ sơ bị HUỶ và không gửi webhook                       |

{% hint style="success" %}
**Mẹo:** Đặt **Số ngày tối đa** lớn hơn **Số ngày tối đa chờ phân tích nghiệp vụ**, nếu không hồ sơ đang chờ thông tin người được bảo hiểm có thể bị huỷ trước khi kịp phân tích lại.
{% endhint %}

### Lưu và kích hoạt

1. Bấm **Lưu** sau khi cấu hình.
2. Tải tài liệu chính sách ([Tài liệu chính sách](tai-lieu-chinh-sach.md)) và chờ tất cả chuyển **INDEXED**.
3. Bấm **Kích hoạt**. Hồ sơ chỉ được đẩy vào **phiên bản đang hoạt động** của quy trình.

{% hint style="warning" %}
**Lưu ý:** Không đổi trạng thái quy trình được khi còn tài liệu chính sách đang **QUEUED/INDEXING**.
{% endhint %}
