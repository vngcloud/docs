# Sử dụng tính năng Lifecycle

## **Tổng quan**

**Lifecycle** trên vStorage là tính năng giúp bạn quản lý vòng đời của các object trong bucket, từ đó giúp tối ưu chi phí lưu trữ. Với Lifecycle, bạn có thể định cấu hình các quy tắc (rules) theo 2 loại:

* **Transition rule:** Rule hỗ trợ di chuyển object giữa các storage class. Bạn có thể thực hiện thiết lập một hoặc nhiều lifecycle rule di chuyển object nếu trong vòng N ngày mà object không được thay đổi. <mark style="color:red;">Lưu ý: Transition rule chỉ được hỗ trợ trên các project loại Pay as you go.</mark>
* **Expiration rule**: Rule hỗ trợ xóa các object theo điều kiện ràng buộc. Bạn có thể thực hiện thiết lập một hoặc nhiều lifecycle rule xóa object sau một khoảng thời gian nhất định kể từ ngày object tồn tại trên hệ thống vStorage.

<figure><img src="../../../../../../.gitbook/assets/lifecylce-transition (1).png" alt=""><figcaption></figcaption></figure>

Tham khảo thêm bảng bên dưới để hiểu cách hoạt động của mỗi storage class:

<table data-full-width="true"><thead><tr><th>Item</th><th>Gold Class</th><th>Instant Archive</th><th data-hidden>Archive</th></tr></thead><tbody><tr><td><strong>Được thiết kế cho</strong></td><td>Dành cho dữ liệu được truy cập thường xuyên, yêu cầu độ trễ thấp và thông lượng cao với thời gian truy xuất tính bằng <strong>mili giây (10 triệu object/ 1 giờ)</strong>.</td><td>Để lưu trữ dữ liệu lâu dài với khả năng truy xuất tính bằng <strong>mili giây (5 triệu object/ 1 giờ)</strong>.</td><td>Để lưu trữ dữ liệu dài hạn được truy cập một hoặc hai lần trong một năm với thời gian truy xuất theo <strong>giờ (5 triệu object/ 12 giờ và 10 triệu object/ 24 giờ).</strong></td></tr><tr><td><strong>Tính bền vững</strong></td><td>99.999999999%</td><td>99.999999999%</td><td>99.999999999%</td></tr><tr><td><strong>Tính sẵn sàng</strong></td><td>99.99%</td><td>99.99%</td><td>99.99%</td></tr><tr><td><strong>Quota tối thiểu</strong></td><td>No</td><td>No</td><td>5 TB</td></tr><tr><td><strong>Thời gian lưu trữ tối thiểu</strong></td><td>No</td><td>No</td><td>90 ngày</td></tr><tr><td><strong>Kích thước object tối thiểu</strong></td><td>0</td><td>0</td><td>128 KB</td></tr><tr><td>T<strong>raffic miễn phí</strong></td><td>Quota x 10</td><td>Quota x 2</td><td>Quota x1</td></tr><tr><td>R<strong>equest miễn phí</strong></td><td>Miễn phí request trên hiệu suất Gold Class</td><td>Miễn phí request trên miễn phí Instant Archive Class</td><td>Miễn phí request trên hiệu suất Archive Class</td></tr></tbody></table>

***

## Với Transition rule

Thực hiện theo hướng dẫn bên dưới để thiết lập transition rule:

1\. Đăng nhập vào [https://vstorage-global.console.greennode.ai](https://vstorage-global.console.greennode.ai/storage/list), sau đó chọn Region **Global**

2\. Chọn **project** chứa **bucket** bạn muốn thiết lập lifecycle. Giả sử tôi có một project loại **Pay as you go** với lớp lưu trữ **Gold** như hình dưới

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-transit-01.png" alt=""><figcaption></figcaption></figure>

3\. Chọn biểu tượng **Thao tác** và chọn **Thiết lập lifecycle.**

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-transit-02.png" alt=""><figcaption></figcaption></figure>

4\. Màn hình **Lifecycle** được hiển thị. Chọn **Tạo một quy tắc lifecycle**.

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-transit-03.png" alt=""><figcaption></figcaption></figure>

5\. Nhập **Tên quy tắc lifecycle**. Tên mà chúng tôi cho phép bạn nhập bao gồm các chữ cái (a-z, A-Z, 0-9, '\_', '-', space). Độ dài tên của bạn phải nằm trong khoảng từ 5 đến 50.

6\. Tại mục **Quy tắc transition**, thiết lập các quy tắc di chuyển object giữa các lớp lưu trữ.

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-transit-04.png" alt=""><figcaption></figcaption></figure>

7\. Nhập **Bộ lọc**. Bộ lọc này được áp dụng cho một lifecycle rule cụ thể. **Mỗi lifecycle rule chỉ được đặt 1 filter duy nhất, nếu bạn muốn áp dụng quy tắc lifecycle mà bạn đang tạo lên tất cả các object thuộc bucket này, hãy để trống trường thông tin này.** Hoặc bạn có thể lọc các object mong muốn áp dụng lifecycle rule thông qua prefix.

8\. Chọn hành động xảy ra với object tại bucket mà bạn chọn, bao gồm:

*   **Chuyển phiên bản hiện tại của các object:**

    * Khi kích hoạt, rule này sẽ tự động di chuyển **phiên bản hiện tại** object từ lớp lưu trữ hiện tại xuống lớp lưu trữ thấp hơn tùy chọn sau một khoảng thời gian nhất định.
    * Bạn có thể nhập số ngày trong phần "**Sau \_\_\_ ngày kể từ khi khởi tạo object**" để định nghĩa số ngày object được di chuyển nếu không có thay đổi.

    <figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-transit-05.png" alt=""><figcaption></figcaption></figure>

**Chuyển phiên bản trước của các object:**

* Khi kích hoạt, rule này sẽ tự động di chuyển **phiên bản không phải là phiên bản hiện tại** (noncurrent versions) object từ lớp lưu trữ hiện tại xuống lớp lưu trữ thấp hơn tùy chọn sau một khoảng thời gian nhất định.
* Bạn có thể nhập số ngày trong phần "**Sau \_\_\_ ngày trở thành phiên bản không hiện hành**" để định nghĩa số ngày object được di chuyển nếu không có thay đổi.

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-transit-06.png" alt=""><figcaption></figcaption></figure>

## Với Expiration rule

Expiration rule là tập quy định tự động xóa object khi đến thời điểm hết hạn. Thực hiện theo hướng dẫn bên dưới để thiết lập expiration rule:

1\. Đăng nhập vào [https://vstorage-global.console.greennode.ai](https://vstorage-global.console.greennode.ai/storage/list).

2\. Chọn **project** chứa **bucket** bạn muốn thiết lập lifecycle.

3\. Chọn biểu tượng **Thao tác** và chọn **Thiết lập lifecycle.**

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-expire-01.png" alt=""><figcaption></figcaption></figure>

4\. Màn hình **Lifecycle** được hiển thị. Chọn **Tạo một quy tắc lifecycle**.

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-expire-02.png" alt=""><figcaption></figcaption></figure>

5\. Nhập **Tên quy tắc lifecycle**. Tên mà chúng tôi cho phép bạn nhập bao gồm các chữ cái (a-z, A-Z, 0-9, '\_', '-', space). Độ dài tên của bạn phải nằm trong khoảng từ 5 đến 50.

6\. Tại mục **Quy tắc expiration**, thiết lập các quy tắc xóa object theo điều kiện ràng buộc.

7\. Nhập **Bộ lọc**. Bộ lọc này được áp dụng cho một lifecycle rule cụ thể. N**ếu bạn muốn áp dụng quy tắc lifecycle mà bạn đang tạo lên tất cả các object thuộc bucket này, hãy để trống trường thông tin này.** Hoặc bạn có thể lọc các object mong muốn áp dụng lifecycle rule thông qua prefix.

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-expire-03.png" alt=""><figcaption></figcaption></figure>

8\. Chọn hành động xảy ra với object tại bucket mà bạn chọn, bao gồm:

* **Xóa phiên bản hiện tại của object**:
  * Khi kích hoạt, rule này sẽ tự động xóa **phiên bản hiện tại** của object sau một khoảng thời gian nhất định.
  * Bạn có thể nhập số ngày trong phần "Sau \_\_\_ ngày kể từ khi khởi tạo object" để định nghĩa số ngày kể từ khi tạo object mà phiên bản hiện tại sẽ hết hạn và bị xóa.
* **Xóa vĩnh viễn các phiên bản không hiện hành**:
  * Rule này áp dụng cho các **phiên bản không phải là phiên bản hiện tại** (noncurrent versions) của object nếu bạn đã bật tính năng Versioning.
  * Bạn có thể định cấu hình để xóa các phiên bản cũ sau một số ngày kể từ khi chúng trở thành phiên bản không phải là phiên bản hiện tại, bằng cách điền vào "Sau \_\_\_ ngày trở thành phiên bản không hiện hành".
* **Xóa các multipart tải lên chưa hoàn thành**:
  * Khi bạn tải lên một object lớn bằng cách chia thành nhiều phần (multipart upload), nhưng quá trình tải lên không hoàn tất, các phần đã tải sẽ bị giữ lại trong S3.
  * Rule này cho phép tự động xóa các phần của **multipart upload không hoàn tất** sau một khoảng thời gian từ khi quá trình tải lên được bắt đầu.
  * Bạn có thể nhập số ngày trong phần "Sau \_\_\_ ngày kể từ khi khởi tạo object" để xác định khoảng thời gian trước khi các phần incomplete của multipart upload bị xóa.
* **Xóa object delete marker đã hết hạn**:
  * Rule này chỉ áp dụng khi bạn đã bật Versioning và có các object delete marker trong bucket.
  * Khi kích hoạt, nó sẽ xóa các **delete marker** đã hết hạn, giúp cải thiện hiệu suất bằng cách làm sạch các marker không còn cần thiết. (Tùy chọn này thường chỉ có thể bật khi có delete marker hết hạn trong bucket.)

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-expire-04.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Lưu ý:**

* Việc xử lý object trong một lần chạy lifecycle rule phụ thuộc vào **số lượng object** trong bucket được thiết lập lifecycle rule của bạn và **workload** của hệ thống chúng tôi. Nếu bucket có **nhiều object** hoặc hệ thống có tải cao, việc xử lý sẽ **chậm và kéo dài qua các ngày kế tiếp**. Nếu bucket có **ít object** hoặc hệ thống có tải thấp, việc xử lý sẽ **nhanh và có thể hoàn thành trong một ngày**. Để đảm bảo việc xử lý object diễn ra hiệu quả và nhanh chóng, bạn nên chia nhỏ các lần chạy lifecycle rule và sử dụng Bộ lọc (Filter) để giảm thiểu số lượng object cần xử lý.
* Với **Transition rule**: bạn chỉ được phép chuyển dữ liệu xuống lớp lưu trữ thấp hơn, không thể tự động chuyển ngược lên lớp cao hơn.
* Bạn không thể bật **Xóa object delete marker đã hết hạn** nếu bạn bật **Xóa phiên bản hiện tại của object**. Các quy tắc này xung đột vì **Xóa phiên bản hiện tại của object** tạo ra một delete marker, trong khi **Xóa object delete marker đã hết hạn** xóa chính delete marker đó khi nó không có phiên bản không phải hiện tại. Bạn không thể đồng thời xóa phiên bản hiện tại và xóa delete marker đã hết hạn kết quả vì quy tắc **Xóa phiên bản hiện tại của object** tạo ra chính thứ (delete marker) mà quy tắc kia đang cố gắng dọn dẹp. Đây là các thao tác tuần tự, không phải đồng thời.
{% endhint %}
