# Đọc kết quả phân tích

## Tiến trình quy trình

Trang chi tiết hồ sơ hiển thị thêm các bước **Tóm tắt hồ sơ**, **Phân tích AI**, **Duyệt kết quả AI**.

<figure><img src="../../.gitbook/assets/Hinh-15-idp.jpg" alt=""><figcaption><p>Tiến trình có các bước AI </p></figcaption></figure>

## Tab Phân tích nghiệp vụ

**Thông tin claim bảo hiểm** (do AI tổng hợp):

* **Người được bảo hiểm**: họ tên, ngày sinh, giới tính, CCCD/CMT, điện thoại, địa chỉ.
* **Người yêu cầu**: họ tên, quan hệ với người được bảo hiểm, CCCD/CMT, điện thoại, email.
* **Hợp đồng & liên hệ**: số hợp đồng, người liên hệ, điện thoại, email.
* **Ngân hàng nhận chi trả**: ngân hàng, số tài khoản, chủ tài khoản.
* Số **%** cạnh mỗi trường là **độ tin cậy** của AI; trường dưới 80% được đánh dấu **⚑** để rà soát.
* **Tóm tắt**, **Diễn biến khám, điều trị** (ngày, bệnh viện · khoa, hình thức, chẩn đoán, chứng từ liên quan) và **Tổng số tiền yêu cầu**.

<figure><img src="../../.gitbook/assets/Hinh-16-idp.jpg" alt=""><figcaption><p>Thông tin claim bảo hiểm</p></figcaption></figure>

**Phân tích nghiệp vụ:**

* 3 chỉ số: **Yêu cầu chi trả**, **Tạm tính thực trả** (kèm số lần khám, phần trong phạm vi, đồng chi trả), **Điểm rủi ro** (lấy từ bước Kiểm tra quy tắc).
* **Khuyến nghị nghiệp vụ** — do AI đề xuất, cần thẩm định viên xác nhận: kết luận, độ tin cậy, tóm tắt và các lý do.

<figure><img src="../../.gitbook/assets/Hinh-17-idp.jpg" alt=""><figcaption><p>Chỉ số và khuyến nghị nghiệp vụ </p></figcaption></figure>

* **Từng lần khám**: bảng chi phí theo Quyền lợi · nhóm · hạng mục với Chứng từ, số lượng, đơn giá, Thành tiền, BHYT, đồng chi trả; các khoản giảm trừ (vượt hạn mức, thời gian chờ, vi phạm quy tắc, đồng chi trả) và **Đề xuất chi trả**. Nút **Đối chiếu ảnh** mở chứng từ gốc bên cạnh.

<figure><img src="../../.gitbook/assets/Hinh-18.jpg" alt=""><figcaption><p>Bảng chi phí theo quyền lợi</p></figcaption></figure>

* **Tổng hợp toàn hồ sơ** theo từng lần khám và **Chi tiết hạn mức theo quyền lợi**: hạn mức theo hợp đồng, phần đã dùng bởi hồ sơ này và phần còn lại.
* **Xuất báo cáo** tải file Excel gồm các sheet Tổng hợp, Lần khám, Chi phí, Hạn mức.

<figure><img src="../../.gitbook/assets/Hinh-19-idp.jpg" alt=""><figcaption><p>Tổng hợp và chi tiết hạn mức</p></figcaption></figure>

## Trạng thái của bước phân tích

| Trạng thái                        | Hiển thị                          | Cách xử lý                                                                                                               |
| --------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Đang chạy                         | Thông báo đang phân tích          | Chờ, trang tự cập nhật                                                                                                   |
| Chờ thông tin người được bảo hiểm | API tra cứu chưa trả được dữ liệu | Sửa dữ liệu OCR mà script tra cứu dùng (hệ thống tự tra lại), hoặc bấm Phân tích lại sau khi hệ thống core đã có dữ liệu |
| Bước phân tích nghiệp vụ thất bại | Thông báo lỗi chi tiết            | Xử lý nguyên nhân ([Xử lý sự cố](xu-ly-su-co.md)) rồi bấm Phân tích lại                                                  |
| Hoàn tất                          | Đầy đủ kết quả                    | —                                                                                                                        |

<figure><img src="../../.gitbook/assets/Hinh-20-idp.jpg" alt=""><figcaption><p>Bước phân tích thất bại </p></figcaption></figure>

Tab **Lịch sử** ghi lại lỗi chi tiết của bước phân tích (lọc **Lỗi**):

<figure><img src="../../.gitbook/assets/Hinh-21-idp.jpg" alt=""><figcaption><p>Lịch sử — lỗi CONTRACT NOT FOUND</p></figcaption></figure>

## Nhận kết quả qua API và webhook

* `GET /api/v2/ingest/{request_id}?result_type=transformed` và payload webhook/REST có thêm 2 khối ở gốc:
  * `claim_summary` — thông tin claim do AI tóm tắt.
  * `ai_analytics` — `status` (RUNNING, WAITING\_POLICY, COMPLETED, FAILED), `error_message`, thời gian chạy và `report` (khuyến nghị, tổng tiền, các lần khám, quyền lợi).
* Ở chặng **Tích hợp**, mục **Gửi webhook khi** có thể chọn thêm các bước: `SUMMARY` (tóm tắt xong), `ANALYTICS` (phân tích xong), `WAITING_INSURED_INFO` (đang chờ thông tin người được bảo hiểm). Mặc định chỉ gửi khi hồ sơ kết thúc.
* Metadata gửi kèm **không** được trả lại trong kết quả hoặc webhook.
