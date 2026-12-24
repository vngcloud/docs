# Làm việc với Service Account

## **Tổng quan**

**Service Account** là một danh tính mà bạn có thể tạo trong tài khoản của mình có các quyền cụ thể. Service Account có một số điểm tương đồng với người dùng IAM. Service Account và IAM User Account đều là danh tính với các Policy cho phép xác định những gì danh tính có thể và không thể làm với tài nguyên Đám mây của VNG. Tuy nhiên, Service Account là danh tính được sử dụng bởi một ứng dụng hoặc một máy chứ không phải một người, để thực hiện các lệnh gọi API được ủy quyền và truy cập các tài nguyên được chỉ định.

***

## Khởi tạo Service Account

Để khởi tạo tài khoản Service Account, hãy làm theo các bước bên dưới:

1. Đăng nhập vào [https://iam.console.greennode.ai/](https://iam.console.greennode.ai/) với tài khoản Root User Account.
2. Chọn mục **Service Account**.
3. Chọn **Create a Service Account.**
4. Tại mục **Add information**, nhập **Name** mà bạn mong muốn. Tên của Service Account phải dài từ 1 (tối thiểu) đến 50 (tối đa) ký tự và chỉ có thể bao gồm các chữ cái viết hoa, viết thường (a-z, A-Z), số (0-9), dấu chấm (.), dấu gạch dưới (\_), dấu gạch ngang (-) và khoảng trắng( ). Tên của Service Account không nên chứa các thông tin nhạy cảm (ví dụ địa chỉ IP, mật khẩu đăng nhập,...) cũng như tên Service Account phải là duy nhất trên một tài khoản GreenNode cho đến khi Service Account đó bị xóa. Ví dụ tên Service Account sau là hợp lệ: SA\_Client\_tool\_01.
5. Tại mục Trusted relationship, nhập Account Root IS nếu bạn muốn thêm thông tin liên kết giữa Service Account và Root User Account.
6. Chọn **Next step**.
7. Tại mục **Add permission**, bạn có thể:
   1. Chọn 1 hoặc nhiều policy mà bạn đang có để liên kết với Service Account. Hệ thống vIAM hỗ trợ bạn gán nhiều policy vào một tài khoản Service Account. Nếu các policy này chứa các quyền hạn độc lập thì chúng sẽ bổ sung cho nhau (tức là danh sách quyền hạn được hợp lại). Ngược lại nếu các policy này chứa các quyền hạn trái ngược thì bạn sẽ không thể truy cập vào tài nguyên tương ứng theo danh sách quyền hạn này (tức là danh sách quyền được hợp lại và khi trái ngược thì sẽ triệt tiêu nhau).
   2. Nếu danh sách policy chưa có policy mà bạn mong muốn, bạn có thể tiếp tục các bước bên dưới và chúng tôi chấp nhận việc khởi tạo policy sau khi khởi tạo tài khoản Service Account.
8. Chọn **Copy** để sao chép Secret key. Bạn bắt buộc phải thu thập được thông tin này để có thể truy cập vào vStorage sử dụng Service Account.
9. Chọn **Download** để tải xuống secret key này và lưu trữ chúng tại thiết bị local của bạn.
10. Chọn **Back to list** để quay lại màn hình chứa danh sách Service Account.

Sau khi bạn thực hiện 10 bước bên trên, một tài khoản Service Account đã được khởi tạo.

<figure><img src="../../../../.gitbook/assets/image (11) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

***

## Phân quyền làm việc với project (vStorage API) cho Service Account

### Khởi tạo IAM Policy

Để khởi tạo một policy sử dụng để truy cập vào tài nguyên vStorage, hãy làm theo các bước bên dưới:

1. Đăng nhập vào [https://iam.console.greennode.ai/](https://iam.console.greennode.ai/) với tài khoản Root User Account.
2. Chọn thư mục **Policy**.
3. Chọn **Create a Policy**.
4. Nhập **Name** và **Description** nếu cho cho Policy.
5. Chọn **Next step**.
6. Chọn **Product là&#x20;**<mark style="background-color:blue;">**vstorage-global**</mark>.
7. Chọn **Actions**:
   1. Chọn **Allow permissions**: mặc định hệ thống vIAM sẽ luôn bật tức là cho phép quyền hạn được áp dụng trên policy. Nếu bạn tắt mode này thì hệ thống sẽ từ chối (đảo chiều) quyền hạn tương ứng.
      1. **Allow permissions**: cho phép truy cập theo action đã chọn.
      2. **Deny permissions**: từ chối truy cập theo action đã chọn.
   2. Chọn <mark style="background-color:blue;">**All vstorage-global actions**</mark> nếu muốn tạo policy có quyền thực hiện tất cả các hành động trên vStorage. Hoặc bạn có thể chọn một số hành động cụ thể mà bạn muốn phân quyền cho Service Account.
8. Chọn **Resources**:
   1. Chọn **All resources** nếu muốn quyền truy cập đã chọn bên trên được phép truy cập vào mọi tài nguyên trên tài khoản của bạn.
   2. Chọn **Specify resources** nếu muốn chỉ định project, bucket, object cụ thể. Bạn có thể nhập thông tin cho mỗi loại tài nguyên bằng 1 trong những cách sau:
      1. **Nhập \*** nếu bạn muốn chọn tất cả tài nguyên.
      2. **Nhập cụ thể ID của project, tên của bucket, tên của object** nếu bạn muốn chỉ định chính xác project, bucket, object đó.
      3. **Nhập tiền tố (prefix)** nếu bạn muốn chỉ định một tập project, bucket, object bắt đầu bằng tiền tố đã khai báo.
   3. Chọn **Any** để cho phép truy cập tới mọi project, bucket, object trong tài khoản của bạn.
9.  Chọn **Request conditions:** nhập điều kiện đặc biệt cho policy nếu có.

    <figure><img src="../../../../.gitbook/assets/Screenshot-4.png" alt=""><figcaption></figcaption></figure>

### Attach IAM Policy vào Service Account

Sau khi bạn đã khởi tạo Service Account và Policy mong muốn, tiếp theo bạn cần liên kết tài khoản Service Account vào policy theo hướng dẫn bên dưới:

1. Đăng nhập vào [https://iam.console.greennode.ai/](https://iam.console.greennode.ai/) với tài khoản Root User Account.
2. Chọn thư mục **Service Account.**
3. Chọn **Service Account** muốn thực hiện gán quyền.
4. Chọn **Attach policies**.
5. Chọn các **policy** mà bạn mong muốn. Hệ thống vIAM hỗ trợ bạn gán nhiều policy vào một tài khoản Service Account. Nếu các policy này chứa các quyền hạn độc lập thì chúng sẽ bổ sung cho nhau (tức là danh sách quyền hạn được hợp lại). Ngược lại nếu các policy này chứa các quyền hạn trái ngược thì bạn sẽ không thể truy cập vào tài nguyên tương ứng theo danh sách quyền hạn này (tức là danh sách quyền được hợp lại và khi trái ngược thì sẽ triệt tiêu nhau).
6. Chọn **Attach**.

<figure><img src="../../../../.gitbook/assets/image (12) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption></figcaption></figure>

***

## Phân quyền làm việc với bucket/ object <a href="#bucket-object-permissions" id="bucket-object-permissions"></a>

Tại Region Global, quyền trên bucket và object cũng được cấp thông qua **IAM Policy**: tại policy của product **vstorage-global** ở phần trên, hãy chọn các action trên bucket và object mà bạn muốn cho phép, và chỉ định bucket, object tại phần **Resources**. Bucket Policy không chấp nhận principal là IAM User Account hoặc Service Account; xem thêm tại [Hạn chế](han-che.md).

Để sử dụng S3 API hoặc 3rd party software với quyền của Service Account, hãy liên kết S3 key vào Service Account theo hướng dẫn tại [Phân quyền cho S3 key](lam-viec-voi-s3-keys.md#attach-s3-key).

***

## Thực hiện làm việc với vStorage API thông qua Service Account

Thực hiện theo các bước bên dưới làm việc với vStorage thông qua Service Account

1. Đăng nhập vào [https://vstorage-global.console.greennode.ai](https://vstorage-global.console.greennode.ai/storage/list).
2. Chọn thư mục **Integration.**
3. Chọn biểu tượng **vStorage API**.
4. Tại mục **Authentication**, bạn cần điền thông tin cần thiết để cấu hình vStorage API của bạn bao gồm:
   1. Nhập **Client ID**. Một **Client ID** là một chuỗi ký tự được sử dụng bởi Service API để định danh ứng dụng, đồng thời cũng được dùng để xây dựng "authorization URL" hiển thị phía người dùng. Bạn có thể tạo và quản lý **Client ID** thông qua hệ thống vIAM. **Client ID** sẽ được tự động sinh ra khi bạn tạo mới một **Service Account**. .
   2. Nhập **Client Secret** tương ứng của **Client ID** vừa nhập. Cặp Client ID và Client Secret được bạn tạo và quản lý thông qua hệ thống vIAM. Bạn có thể chọn [Click here to manage your Client ID.](https://iam.console.greennode.ai/service-accounts) để chúng tôi điều hướng bạn tới hệ thống vIAM và chi tiết là các màn hình quản lý Service Account.
5. Sau khi hoàn tất chọn cấu hình **xác thực**, chọn **Authentication** để chuyển tới màn hình **Configuration. Tại đây bạn có thể sử dụng trực tiếp các vStorage API hoặc bạn có thể sử dụng API thông qua Postman**. Bạn luôn có thể quay lại đây để thay đổi thông tin **Cấp quyền** của mình, sau đó chọn lại **Xác thực** để cập nhật danh sách S3 Rest API theo thông số mới của bạn.

Chi tiết, vui lòng tham khảo thêm tại [https://docs.api.greennode.ai/service-docs/vstorage-api.html](https://docs.api.greennode.ai/service-docs/vstorage-api.html).

<figure><img src="../../../../.gitbook/assets/image (1047).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (1048).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (1049).png" alt=""><figcaption></figcaption></figure>

***

## Chứng thực với Service Account

Để sử dụng vStorage APIs, người dùng sẽ sử dụng khóa **client ID** và **client secret** để được chứng thực thông qua máy chủ ([https://iamapis.vngcloud.vn/accounts-api/v2/auth/token](https://iamapis.vngcloud.vn/accounts-api/v2/auth/token)) dùng phương thức OAuth2.

**Header**

> 'Authorization':'Basic Base64(clientID:clientSecret)'

**Request body**

> 'grant\_type':'client\_credentials'&#x20;
>
> 'scope':'email'

**Response**

> 'token\_type':'bearer'\
> 'access\_token':'koxoQrfdAhCFIRl1Sy897kRuHcOlswcW'\
> 'expires\_in':7200

Nếu thông tin đăng nhập được xác thực, một **access\_token** sẽ được trả về. Người dùng sẽ sử dụng **access\_token** để truy cập tài nguyên.



**Ví dụ:**

> curl -X POST 'https://iamapis.vngcloud.vn/accounts-api/v2/auth/token'\
> -H 'Content-Type: application/json'\
> -H 'Authorization: Basic ZGM3MTYxNTYtMjQwMi00MDg2LTliYWItZGU5OTIxODVlYjU1OmJhYjYzYTZmLWYzOGUtNDZmNC05NjIyLTYzNTQwNGQ4MDFlNQ=='\
> -d '{ "grant\_type": "client\_credentials", "scope":"email" }'
>
>
>
> {"token\_type":"Bearer","access\_token":"eyJhbGciOiJSUz......GWug","expires\_in":1800,"refresh\_expires\_in":0}

***

## Xóa Service Account

Để hủy (xóa) một tài khoản Service Account đã tạo trước đó, hãy làm theo hướng dẫn bên dưới:

1. Đăng nhập vào [https://iam.console.greennode.ai/](https://iam.console.greennode.ai/) với tài khoản Root User Account.
2. Chọn mục **Service Account**.
3. Trên danh sách các Service Account đang có, bạn hãy chọn một hoặc nhiều tài khoản Service Account mà bạn muốn hủy bỏ (xóa).
4. Chọn **Delete**.

Kể từ thời điểm Service Account bị hủy thành công, bạn sẽ không thể sử dụng Service Account này để truy xuất vào vStorage. Hãy thận trọng khi thực hiện thao tác hủy (xóa) tài khoản Service Account bởi bạn sẽ không thể khôi phục tài khoản đã xóa này.
