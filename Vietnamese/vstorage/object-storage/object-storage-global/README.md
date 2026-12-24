# Object storage (Global)

GreenNode giới thiệu tới bạn **Region Global** cho dịch vụ vStorage, xây dựng trên nền tảng lưu trữ thế hệ mới nhất với kiến trúc đa vùng (multi-zone). Những tính năng nổi bật tại region này bao gồm:

* **Kiến trúc đa vùng, tự động định tuyến**: Bạn chỉ sử dụng một endpoint duy nhất. GeoDNS tự động điều hướng request đến zone gần nhất và dữ liệu được nhân bản giữa các zone.
* **Hiệu năng vượt trội**: Nền tảng Ceph Tentacle (v20) xử lý tốt hơn các workload có nhiều object nhỏ và lượng truy cập đồng thời cao.
* **Bảo mật nâng cao**: Region Global hỗ trợ mã hóa SSE-S3, SSE-C và [temporary credentials](quan-ly-truy-cap/temporary-credentials.md) giới hạn trong một object prefix.
* **Gói lưu trữ linh hoạt**: Chúng tôi cung cấp các gói lưu trữ như Gold, Instant Archive để phù hợp với nhu cầu của bạn.

Bắt đầu với vStorage tại Region Global theo [hướng dẫn này](bat-dau-voi-object-storage/README.md).

{% hint style="info" %}
Một số hình ảnh trong phần này được chụp tại region khác của vStorage. Giao diện của Region Global có thể khác đôi chút; khi có khác biệt, hãy làm theo các bước mô tả bằng chữ.
{% endhint %}

***

## **Thông tin region** <a href="#farm" id="farm"></a>

<table data-full-width="true"><thead><tr><th>Region</th><th>Region ID</th><th>vStorage endpoint</th><th>Mô tả</th></tr></thead><tbody><tr><td>Global</td><td>8b1e9c9b-7123-54a5-ua8f-2d67d71c9000</td><td>https://VSTORAGE_GLOBAL_ENDPOINT</td><td>Region đa vùng (multi-zone), sử dụng một endpoint duy nhất cho tất cả các zone.</td></tr></tbody></table>

{% hint style="info" %}
`VSTORAGE_GLOBAL_ENDPOINT` trong tài liệu này là ký hiệu thay cho S3 endpoint của Region Global. Hãy thay bằng giá trị `host_base` hiển thị tại tab **Connection information** của project trên vStorage Portal.
{% endhint %}

***

## **Zone** <a href="#zone" id="zone"></a>

Zone là một vị trí lưu trữ riêng biệt trong Region Global. Bạn chọn zone khi [khởi tạo project](bat-dau-voi-object-storage/buoc-1-khoi-tao-project.md); zone này là **zone chính (primary zone)** của các bucket thuộc project. Dù chọn zone nào, bạn vẫn kết nối qua cùng một endpoint.

Bạn có thể xem zone của từng project tại danh sách project và **Zone chính** của bucket tại trang chi tiết bucket. Để lấy danh sách zone qua API, xem [API developers](api-developers.md#zones).

***

## Khác biệt so với region HAN02 và HCM04 <a href="#differences" id="differences"></a>

<table data-full-width="true"><thead><tr><th>Tính năng</th><th>Global</th><th>HAN02 / HCM04</th></tr></thead><tbody><tr><td>Chọn zone khi khởi tạo project</td><td>Có</td><td>Không</td></tr><tr><td>Temporary credentials (STS)</td><td>Có</td><td>Không</td></tr><tr><td>Khởi tạo và phân quyền S3 key</td><td>Trên vIAM</td><td>Trên vStorage Portal</td></tr><tr><td>Bucket Policy cho IAM User Account và Service Account</td><td>Không, sử dụng IAM Policy</td><td>Có</td></tr><tr><td>Event notification</td><td>Không</td><td>Có</td></tr></tbody></table>

***

## Hạn mức tài nguyên

Xem tại [Hạn mức tài nguyên](han-muc-tai-nguyen.md).

***

## **Gói lưu trữ** <a href="#storage-class" id="storage-class"></a>

<table data-full-width="true"><thead><tr><th>Gói lưu trữ</th><th>Mục đích sử dụng</th></tr></thead><tbody><tr><td>Gold</td><td>Dữ liệu truy cập thường xuyên, cần độ trễ thấp và thông lượng cao.</td></tr><tr><td>Instant Archive</td><td>Dữ liệu lưu trữ dài hạn nhưng vẫn cần truy xuất trong vài mili giây.</td></tr></tbody></table>
