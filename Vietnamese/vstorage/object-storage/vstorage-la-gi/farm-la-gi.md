# Farm là gì?

Farm là một thuật ngữ dùng riêng cho vStorage, farm được chúng tôi định nghĩa là một hệ thống bao gồm cơ sở hạ tầng, dịch vụ, v.v. được triển khai tại một vị trí cụ thể thuộc 2 region Hà Nội và Hồ Chí Minh với mục đích cung cấp dịch vụ lưu trữ vStorage. Tương tự như region, bạn có thể chọn một farm làm nơi lưu trữ dữ liệu của bạn, việc chọn farm hợp lý sẽ giảm tải cho hệ thống cũng như tối ưu chi phí hoạt động lưu trữ cho doanh nghiệp của bạn.

***

#### Danh sách các farm vStorage cung cấp <a href="#farmlagi-danhsachcacfarmvstoragecungcap" id="farmlagi-danhsachcacfarmvstoragecungcap"></a>

* Hiện tại, chúng tôi cung cấp cho bạn 4 farm được mô tả ở bảng bên dưới:

<table data-header-hidden data-full-width="true"><thead><tr><th></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><td><strong>Farm</strong></td><td><strong>Farm ID</strong></td><td><strong>Authentication endpoint</strong></td><td><strong>vStorage endpoint</strong></td><td><strong>Mục đích sử dụng</strong></td></tr><tr><td>HCM03</td><td>8b1e9c9b-7123-54a5-ua8f-2d67d71c9212</td><td>https://hcm03.auth.vstorage.vngcloud.vn/v3</td><td>https://hcm03.vstorage.vngcloud.vn</td><td>Farm phục vụ đa mục đích và được dùng chung cho dữ liệu khởi tạo project tại Region Hồ Chí Minh.</td></tr><tr><td>HAN02</td><td>5d10c8ba-7187-4acc-b8c5-2d67d71c9202</td><td></td><td><a href="https://han02.vstorage.vngcloud.vn">https://han02.vstorage.vngcloud.vn</a></td><td>Farm phục vụ đa mục đích và được dùng chung cho dữ liệu khởi tạo project tại Region Hà Nội.</td></tr><tr><td>HCM04</td><td>8b1e9c9b-7123-54a5-ua8f-2d67d71c9204</td><td></td><td><a href="https://hcm04.vstorage.vngcloud.vn">https://hcm04.vstorage.vngcloud.vn</a></td><td>Farm phục vụ đa mục đích và được dùng chung cho dữ liệu khởi tạo project tại Region Hồ Chí Minh.</td></tr><tr><td>Global</td><td>8b1e9c9b-7123-54a5-ua8f-2d67d71c9000</td><td></td><td>Xem tại <a href="../object-storage-global/README.md">Object storage (Global)</a></td><td>Farm đa vùng (multi-zone), sử dụng một endpoint duy nhất cho tất cả các zone.</td></tr></tbody></table>

* GreenNode cung cấp tính năng mã hóa nội dung tệp tin (object) được lưu trữ trên dịch vụ vStorage thông qua 2 mode encryption là sse-c và sse-s3 (HCM04/HAN02/Global) hoặc bằng cách sử dụng endpoint encrypt (HCM03). Khi khách hàng tải lên tệp tin thông qua endpoint này, dữ liệu sẽ được tự động mã hóa trước khi lưu trữ. Cơ chế này mang lại lợi ích bảo mật cao cho dữ liệu nhạy cảm. Cụ thể, bạn có thể sử dụng vStorage endpoint với thông số như sau:

<table data-view="cards" data-full-width="true"><thead><tr><th></th><th></th><th></th><th></th><th></th></tr></thead><tbody><tr><td><strong>Farm</strong></td><td><strong>Farm ID</strong></td><td><strong>Authentication endpoint</strong></td><td><strong>vStorage endpoint</strong></td><td><strong>Mục đích sử dụng</strong></td></tr><tr><td>HCM03</td><td>8b1e9c9b-7123-54a5-ua8f-2d67d71c9212</td><td>https://hcm03.auth.vstorage.vngcloud.vn/v3</td><td>https://hcm03-encrypt-vstorage.vngcloud.vn</td><td>Khi sử dụng encryption endpoint này, dữ liệu của bạn sẽ được tự động mã hóa khi tải tệp tin lên vStorage theo đúng chuẩn mã hóa AES-256.</td></tr></tbody></table>

{% hint style="info" %}
**Chú ý:**

* Khi bạn tải lên tệp tin thông qua encryption endpoint, tệp tin sẽ được mã hóa trước khi được lưu trữ trên vStorage. Lúc này,để tải xuống tệp tin, bạn có thể sử dụng bất kỳ vStorage endpoint nào thuộc farm HCM03 và tệp tin khi tải xuống đã được giải mã.
* Tải lên tệp tin thông qua encrypption endpoint sẽ bảo mật tệp tin của bạn hơn nhưng có thể làm giảm tốc độ tải lên. Tốc độ tải lên trung bình khi sử dụng encryption enpoint có thể giảm từ 5% đến 10% so với việc tải lên sử dụng endpoint thông thường.
{% endhint %}

Đối với mỗi farm, ngoài các tính năng vStorage chung, sẽ có một số tính năng riêng biệt đặc trưng cho farm đó. Chi tiết sẽ được chúng tôi cập nhật sớm nhất tại đây. Bạn cũng có thể yêu cầu chúng tôi cung cấp một farm đặc biệt nếu dữ liệu bạn cần lưu trữ đủ lớn và là dữ liệu đặc thù. Để liên hệ với chúng tôi, bạn có thể yêu cầu hỗ trợ hay liên hệ trực tiếp tới nhân viên GreenNode đang hỗ trợ của bạn.
