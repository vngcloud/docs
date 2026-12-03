# Luồng hỗ trợ xử lý nghiệp vụ

## Business analytics là gì

Business analytics (Phân tích nghiệp vụ) là chặng AI chạy sau khi hồ sơ đã qua OCR và kiểm tra quy tắc. Với nghiệp vụ **Claim bảo hiểm sức khoẻ**, chặng này gồm 2 tính năng:

| Tính năng              | Kết quả                                                                                                                                                                                 |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tóm tắt hồ sơ bảo hiểm | AI tổng hợp Thông tin claim bảo hiểm: người được bảo hiểm, người yêu cầu, hợp đồng & liên hệ, ngân hàng nhận chi trả, tóm tắt và diễn biến từng lần khám.                               |
| Phân tích nghiệp vụ    | AI đối chiếu hồ sơ với hợp đồng và quy tắc bảo hiểm đã tải lên, đưa ra khuyến nghị kèm trích dẫn điều khoản, bảng chi phí theo quyền lợi, số tiền tạm tính thực trả và hạn mức còn lại. |

### Vị trí trong quy trình

<figure><img src="../../.gitbook/assets/Hinh-01-idp.png" alt=""><figcaption><p>Vị trí Business analytics trong quy trình </p></figcaption></figure>

**Tóm tắt hồ sơ** chạy ngay sau bước Kiểm tra, trước bước duyệt thủ công. Nếu tóm tắt lỗi, hồ sơ **vẫn chạy tiếp**.

* **Phân tích AI** chỉ chạy với hồ sơ đã qua bước duyệt (tự duyệt hoặc người duyệt bấm Phê duyệt). Hồ sơ bị từ chối ở bước Kiểm tra hoặc bước duyệt sẽ **không được phân tích**.
* **Duyệt kết quả AI** hiện được hệ thống **tự động duyệt**: kết quả phân tích là gợi ý để thẩm định viên tham khảo, không chặn hồ sơ.

### Các bước bắt buộc để chạy được

1. Quy trình chọn **Loại nghiệp vụ** Claim bảo hiểm sức khoẻ và bật **Phân tích nghiệp vụ** ([Chuẩn bị và cấu hình](chuan-bi-va-cau-hinh.md)).
2. Vào quy trình → chặng **Phân tích nghiệp vụ** → **Tài liệu chính sách** → **Tải tài liệu** ([Tài liệu chính sách](tai-lieu-chinh-sach.md)):
   * **Hợp đồng** của bên mua bảo hiểm — **bắt buộc**.
   * **Quy tắc bảo hiểm** (loại Tài liệu chính sách) — nên có; mỗi quy trình dùng một bộ quy tắc.
3. Chờ tài liệu chuyển trạng thái **INDEXED**.
4. **Kích hoạt** phiên bản quy trình.
5. Đẩy hồ sơ có **số hợp đồng khớp** với hợp đồng đã INDEXED — gửi qua metadata ([Metadata và đẩy hồ sơ](metadata-va-day-ho-so.md)) hoặc có trên Giấy yêu cầu bồi thường.

{% hint style="warning" %}
**Lưu ý:** Chưa có hợp đồng nào được tải lên và INDEXED trong quy trình, hoặc số hợp đồng của hồ sơ không khớp, thì bước phân tích **thất bại** với lỗi `CONTRACT NOT FOUND`.
{% endhint %}

## Nội dung hướng dẫn

* [Chuẩn bị và cấu hình](chuan-bi-va-cau-hinh.md)
* [Tài liệu chính sách](tai-lieu-chinh-sach.md)
* [Cách hệ thống tìm hợp đồng](cach-he-thong-tim-hop-dong.md)
* [Metadata và đẩy hồ sơ](metadata-va-day-ho-so.md)
* [Đọc kết quả phân tích](doc-ket-qua-phan-tich.md)
* [Xử lý sự cố](xu-ly-su-co.md)
