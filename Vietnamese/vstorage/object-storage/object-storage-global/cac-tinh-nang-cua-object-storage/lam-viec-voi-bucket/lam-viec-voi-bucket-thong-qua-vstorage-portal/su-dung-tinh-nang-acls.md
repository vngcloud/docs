# Sử dụng tính năng ACLs

## **Tổng quan**

**Access Control List (ACL)** trên vStorage là một tính năng cho phép quản lý quyền truy cập vào bucket và các object bên trong bucket. ACL cung cấp các cấp độ truy cập cơ bản mà bạn có thể thiết lập cho người dùng Root user account khác trên vStorage. Dưới đây là hướng dẫn cơ bản để sử dụng tính năng ACLs:

1. Đăng nhập vào [https://vstorage-global.console.greennode.ai](https://vstorage-global.console.greennode.ai/storage/list).
2. Chọn biểu tượng <img src="../../../../../../.gitbook/assets/image (7) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt="" data-size="line">tại **project** chứa **bucket** bạn muốn phân quyền.
3. Lấy thông tin **vStorage principal ID** của tài khoản vStorage mà bạn muốn phân quyền. Chủ tài khoản đó có thể sao chép thông tin này trên vStorage Portal bằng cách chọn **Thêm bucket ngoài** tại Region Global.

{% hint style="info" %}
Bạn không thể phân quyền cho IAM User Account hoặc Service Account tại đây. Hãy sử dụng IAM Policy, xem tại [Quản lý truy cập](../../../quan-ly-truy-cap/README.md).
{% endhint %}

4. Tiếp tục chọn **Bucket** bạn muốn thực hiện thiết lập ACLs.
5. Chọn biểu tượng **Thao tác** và chọn **Thiết lập ACLs.**

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-acls-01.png" alt=""><figcaption></figcaption></figure>

6. Tại đây, bạn có thể lựa chọn tập người dùng và quyền truy cập tương ứng. Cụ thể:&#x20;

* **Các tập người dùng trong ACL:** ACL cho phép thiết lập quyền truy cập cho các kiểu người dùng sau:
  * **Quyền truy cập của chủ sở hữu**: Người sở hữu bucket.
  * **Những tài khoản khác**: Người dùng có vStorage principal ID cụ thể mới được phép truy cập vào tài nguyên. Xem cách lấy ID này tại bước 3.
* Các quyền có thể cấp:

<table><thead><tr><th width="175">Quyền</th><th>Bucket ACLs</th><th>Object ACLs</th></tr></thead><tbody><tr><td><code>READ</code></td><td><ul><li><code>ListObjects</code>: Người dùng có thể xem danh sách tất cả objects thuộc bucket.</li></ul></td><td><ul><li><code>ReadObject</code>: Người dùng có thể xem thông tin chi tiết một object (object's data and object's metadata)</li></ul></td></tr><tr><td><code>WRITE</code></td><td><ul><li><code>WriteObjects</code>: Người dùng có thể tải objects lên bucket.</li></ul></td><td><ul><li>Không hỗ trợ</li></ul></td></tr><tr><td><code>READ + WRITE</code></td><td><ul><li><code>ListObjects</code> + <code>WriteObjects</code>: Người dùng có thể xem danh sách objects thuộc bucket và tải object lên bucket này.</li></ul></td><td><ul><li><code>ReadObject</code>: Người dùng có thể xem thông tin chi tiết một object (object's data and object's metadata)</li></ul></td></tr></tbody></table>

* **Ngoài ra, các quyền ReadBucketACL, WriteBucketACL, ReadObjectACL, WriteObjectACL:** Cho phép người dùng có thể xem thông tin/ cập nhật cấu hình ACLs của bucket hoặc object.

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-acls-02.png" alt=""><figcaption></figcaption></figure>

7. Chọn **Cập nhật** để lưu lại cấu hình đã thiết lập cho ACLs.

***

## Ví dụ minh họa

### **Ví dụ 1: Cấp quyền FULL\_CONTROL cho một tài khoản vStorage khác**

{% hint style="info" %}
Chú ý:&#x20;

* Để cấp quyền truy cập vào resource cho một tài khoản vStorage khác, bạn cần biết thông tin vStorage principal ID của người dùng mà bạn muốn chia sẻ quyền truy cập. Bạn có thể xem thông tin vStorage principal ID theo hướng dẫn bên trên.
{% endhint %}

* Trong **Những tài khoản khác**, nhập **vStorage principal ID** của tài khoản mà bạn muốn cấp quyền.
* Chọn **List, Write** ở cột **Objects** để cấp quyền liệt kê danh sách object thuộc bucket và tải object lên bucket này. Chọn **Read, Write** ở cột **Bucket ACL** để cấp quyền xem và cập nhật ACLs của bucket.
* Chọn **Cập nhật**.

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-acls-03.png" alt=""><figcaption></figcaption></figure>

* Như hình bên trên, tôi đã phân quyền làm việc trên `bucket01` cho người dùng `demoiaas02-053461`. Lúc này, người dùng `demoiaas02-053461` có thể sử dụng tính năng **Thêm bucket ngoài** để thêm bucket được chia sẻ này và danh sách bucket của bạn:&#x20;

<figure><img src="../../../../../../.gitbook/assets/global-vi-bucket-acls-04.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Chú ý:**

* **Kiểm soát quyền công khai (Everyone)**: Chỉ nên sử dụng quyền public khi cần thiết vì ACL có thể dẫn đến việc tiết lộ dữ liệu không mong muốn. Nếu bạn muốn quản lý quyền truy cập chi tiết, thì nên dùng **Bucket Policy** thay vì **ACL** công khai. Sử dụng Bucket Policy cho phép bạn chỉ định điều kiện truy cập chi tiết hơn, ví dụ như **giới hạn IP**, **yêu cầu xác thực**, hoặc các điều kiện bảo mật cụ thể.
* **Kết hợp với Bucket Policy**: ACL có thể được dùng song song với Bucket Policy, nhưng cần chú ý để tránh xung đột trong việc cấp quyền. Ví dụ: Nếu ACL cho phép mọi người có thể ListObjects trong bucket, nhưng Bucket Policy lại từ chối truy cập từ các nguồn public, thì người dùng sẽ không thể truy cập object công khai.
* **Giới hạn của ACL**: ACL không hỗ trợ điều kiện phức tạp như Bucket Policy, nên chỉ thích hợp cho các tình huống cấp quyền đơn giản. Khi bạn cần kiểm soát phức tạp hơn, hãy xem xét kết hợp với Bucket Policy.
{% endhint %}
