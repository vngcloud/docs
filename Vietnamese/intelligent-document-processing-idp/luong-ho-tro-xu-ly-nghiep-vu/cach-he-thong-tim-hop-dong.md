# Cách hệ thống tìm hợp đồng

## Số hợp đồng lấy từ đâu

AI lấy số hợp đồng theo thứ tự ưu tiên, **nguồn đầu tiên có giá trị sẽ được dùng**:

| Ưu tiên | Nguồn                                           | Khi nào có                                 |
| ------- | ----------------------------------------------- | ------------------------------------------ |
| 1       | insured\_person.contract\_number từ API tra cứu | API tra cứu bật và trả dữ liệu thành công  |
| 2       | insured\_person.contract\_number trong metadata | API tra cứu tắt và metadata có số hợp đồng |
| 3       | Số hợp đồng đọc trên Giấy yêu cầu bồi thường    | Hai nguồn trên không có                    |

Sau đó AI tìm **hợp đồng đã INDEXED trong cùng quy trình** có số trùng khớp. So khớp không phân biệt hoa/thường, bỏ khoảng trắng, chuẩn hoá dấu gạch. Nếu nhiều tài liệu cùng một số hợp đồng, tài liệu cập nhật gần nhất được dùng. Quy tắc bảo hiểm được lấy từ tài liệu chính sách mới nhất của quy trình.

| Kết quả                                        | Thông báo trong Lịch sử                                           |
| ---------------------------------------------- | ----------------------------------------------------------------- |
| Không có số hợp đồng từ cả 3 nguồn             | CONTRACT NUMBER NOT FOUND                                         |
| Có số nhưng không khớp hợp đồng nào đã INDEXED | CONTRACT NOT FOUND: Không có hợp đồng đã index nào khớp số \[...] |
| Các số đọc được khớp nhiều hợp đồng khác nhau  | CONTRACT\_AMBIGUOUS                                               |

## Thông tin người được bảo hiểm và hạn mức lấy từ đâu

| Tình huống                                 | Dữ liệu AI dùng                                                                                             |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| API tra cứu bật và thành công              | Dữ liệu từ API (người được bảo hiểm, quyền lợi, lịch sử hợp đồng). Metadata bị bỏ qua.                      |
| API tra cứu bật nhưng lỗi/không có dữ liệu | Chưa phân tích — hồ sơ chờ thông tin người được bảo hiểm                                                    |
| API tra cứu tắt                            | Metadata gửi kèm hồ sơ                                                                                      |
| API tra cứu tắt, không có metadata         | Chỉ dùng số hợp đồng đọc trên Giấy yêu cầu bồi thường; gói, ngày tham gia và hạn mức đã dùng không xác định |

{% hint style="info" %}
**Kiểm thử trên công cụ khi chưa có hệ thống core:** tạo phiên bản quy trình **tắt API tra cứu**, kích hoạt, rồi đẩy hồ sơ **kèm metadata** theo [Metadata và đẩy hồ sơ](metadata-va-day-ho-so.md). Đây là cách duy nhất để AI có đúng số hợp đồng, gói và hạn mức khi không có hệ thống core.
{% endhint %}
