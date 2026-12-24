# Hạn mức tài nguyên

Bảng sau đây liệt kê các hạn mức áp dụng cho tài nguyên vStorage tại Region Global.

## Tài nguyên <a href="#resources" id="resources"></a>

<table data-full-width="true"><thead><tr><th>Item</th><th>Limit</th><th>Mô tả</th></tr></thead><tbody><tr><td>Project/ Root User Account</td><td>10</td><td>1 Root User Account được phép khởi tạo tối đa 10 project trên Region Global</td></tr><tr><td>S3 key/ Root User Account</td><td>10</td><td>1 Root User Account được phép khởi tạo tối đa 10 S3 key</td></tr><tr><td>Bucket/ Project</td><td>1000</td><td>Số lượng bucket tối đa có thể tạo trên một project</td></tr><tr><td>Object/ Bucket</td><td>600 triệu</td><td>Số lượng object tối đa được lưu trữ trên một bucket</td></tr><tr><td>Lifecycle rule/ Bucket</td><td>50</td><td>Số lượng lifecycle rule tối đa trên một bucket</td></tr><tr><td>Temporary credentials: thời gian hiệu lực</td><td>15 phút đến 12 giờ</td><td>Xem <a href="quan-ly-truy-cap/temporary-credentials.md">Temporary credentials</a></td></tr><tr><td>Pre-signed URL: thời gian hiệu lực</td><td>7 ngày</td><td>Thời gian hiệu lực tối đa của pre-signed URL tải lên được tạo qua vStorage API</td></tr></tbody></table>

## Bandwidth <a href="#bandwidth" id="bandwidth"></a>

<table data-full-width="true"><thead><tr><th>Region</th><th>Download BW Domestic</th><th>Upload BW Domestic</th></tr></thead><tbody><tr><td>Global</td><td>10Gbps shared</td><td>10Gbps shared</td></tr></tbody></table>

## Tần suất request <a href="#request-rate" id="request-rate"></a>

* Theo IP

<table data-full-width="true"><thead><tr><th>Gói lưu trữ</th><th>Put + Delete request</th><th>Get request</th></tr></thead><tbody><tr><td>Gold</td><td>200 request/s/IP</td><td>500 request/s/IP</td></tr><tr><td>Instant Archive</td><td>200 request/s/IP</td><td>500 request/s/IP</td></tr></tbody></table>

* Theo path

<table data-full-width="true"><thead><tr><th>Gói lưu trữ</th><th>Tất cả request</th><th>Put request</th><th>Get request</th><th>Delete request</th></tr></thead><tbody><tr><td>Gold</td><td>4000 request/s/path</td><td>1500 request/s/path</td><td>2500 request/s/path</td><td>1000 request/s/path</td></tr><tr><td>Instant Archive</td><td>2000 request/s/path</td><td>800 request/s/path</td><td>1500 request/s/path</td><td>400 request/s/path</td></tr></tbody></table>
