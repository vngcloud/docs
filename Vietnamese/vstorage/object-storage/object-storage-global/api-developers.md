# API developers

Object Storage (Global) cung cấp một loạt API để quản lý dữ liệu và tương tác với các tài nguyên lưu trữ đám mây của bạn. Dưới đây là một tóm tắt về các loại API chính mà chúng tôi đang cung cấp:

* **vStorage API:** bạn có thể sử dụng **Service Account** để authenticate và làm việc với **project, bucket, object, report** thông qua API.
* **S3 API**: bạn có thể sử dụng **S3 keys** để authenticate và làm việc với **bucket, object** thông qua API.

## vStorage API - Authentication

Thực hiện theo các bước bên dưới làm việc với vStorage thông qua Service Account

1. Đăng nhập vào [https://vstorage-global.console.greennode.ai](https://vstorage-global.console.greennode.ai/storage/list)
2. Chọn thư mục **Integration.**
3. Chọn biểu tượng **vStorage API**.
4. Tại mục **Authentication**, bạn cần điền thông tin cần thiết để cấu hình vStorage API của bạn bao gồm:
   1. Nhập **Client ID**. Một **Client ID** là một chuỗi ký tự được sử dụng bởi Service API để định danh ứng dụng, đồng thời cũng được dùng để xây dựng "authorization URL" hiển thị phía người dùng. Bạn có thể tạo và quản lý **Client ID** thông qua hệ thống vIAM. **Client ID** sẽ được tự động sinh ra khi bạn tạo mới một **Service Account**.
   2. Nhập **Client Secret** tương ứng của **Client ID** vừa nhập. Cặp Client ID và Client Secret được bạn tạo và quản lý thông qua hệ thống vIAM. Bạn có thể chọn [Click here to manage your Client ID.](https://iam.console.greennode.ai/service-accounts) để chúng tôi điều hướng bạn tới hệ thống vIAM và chi tiết là các màn hình quản lý Service Account.
5. Sau khi hoàn tất chọn cấu hình **xác thực**, chọn **Authentication** để chuyển tới màn hình **Configuration. Tại đây bạn có thể sử dụng trực tiếp các vStorage API hoặc bạn có thể sử dụng API thông qua Postman**. Bạn luôn có thể quay lại đây để thay đổi thông tin **Cấp quyền** của mình, sau đó chọn lại **Xác thực** để cập nhật danh sách S3 Rest API theo thông số mới của bạn.

<figure><img src="../../../.gitbook/assets/image (1047).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (1048).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (1049).png" alt=""><figcaption></figcaption></figure>

## vStorage API - Các điểm khác biệt tại Region Global <a href="#global-api" id="global-api"></a>

Host vStorage API của Region Global là `api.vstorage.greennode.ai`.

### Lấy danh sách zone <a href="#zones" id="zones"></a>

```bash
curl 'https://api.vstorage.greennode.ai/api/v1/zones' \
  -H 'Authorization: Bearer <access_token>'
```

### Chọn zone khi khởi tạo project <a href="#create-project-zone" id="create-project-zone"></a>

`POST /api/v1/projects` có thêm tham số `zoneName`. Hãy sử dụng giá trị `zoneName` trả về từ API ở trên. Nếu để trống, hệ thống sử dụng zone mặc định.

### Khởi tạo temporary credentials <a href="#sts-credentials" id="sts-credentials"></a>

Sử dụng `POST /api/v1/users/sts_credentials`. Xem tại [Temporary credentials](quan-ly-truy-cap/temporary-credentials.md#api).

### Khởi tạo pre-signed URL để tải lên <a href="#upload-tempurls" id="upload-tempurls"></a>

`contentType` là tham số bắt buộc khi gọi `POST /api/v1/projects/{project_id}/buckets/{bucket}/objects/{object}/upload_tempurls`. Giá trị này nằm trong chữ ký, vì vậy request tải lên phải gửi header `Content-Type` giống hệt:

```bash
curl -X POST 'https://api.vstorage.greennode.ai/api/v1/projects/<project-id>/buckets/<bucket-name>/objects/photo.png/upload_tempurls' \
  -H 'Authorization: Bearer <access_token>' \
  -H 'Content-Type: application/json' \
  -d '{"timeExpire": 3600, "contentType": "image/png"}'

curl -X PUT '<pre-signed-url>' -H 'Content-Type: image/png' --data-binary @photo.png
```

`timeExpire` tính bằng giây; pre-signed URL có hiệu lực tối đa 7 ngày.

## S3 API - Authentication

* Type: AWS Signature
* Access Key: khởi tạo trên vIAM, xem tại [Làm việc với S3 Keys](quan-ly-truy-cap/lam-viec-voi-s3-keys.md).
* Secret Key: khởi tạo trên vIAM, xem tại [Làm việc với S3 Keys](quan-ly-truy-cap/lam-viec-voi-s3-keys.md).
* Region: `vn-south-1`
* Endpoint: https://s3.vn-south-1.greennode.ai

Ví dụ:

<figure><img src="../../../.gitbook/assets/image (1056).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (714).png" alt=""><figcaption></figcaption></figure>

***

## Làm việc với Bucket

Những API này cho phép bạn quản lý các bucket

### 1. Những API cơ bản

*   **Create Bucket**: Tạo một bucket mới.

    * Đường dẫn: `PUT /<bucket-name>`
    * Ví dụ: `PUT https://s3.vn-south-1.greennode.ai/demobucket`
    * Hoặc Curl qua lệnh:

    ```
    curl --location --request PUT 'https://s3.vn-south-1.greennode.ai/demobucket' \
    --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
    --header 'X-Amz-Date: 20240829T041014Z' \
    --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
    ```
*   **List Buckets**: Liệt kê tất cả các bucket thuộc về người dùng.

    * Đường dẫn: `GET /`
    * Ví dụ: `GET https://s3.vn-south-1.greennode.ai/`
    * Hoặc Curl qua lệnh:

    ```
    curl --location 'https://s3.vn-south-1.greennode.ai/' \
    --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
    --header 'X-Amz-Date: 20240829T041050Z' \
    --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
    ```
* **Delete Bucket**: Xóa một bucket (chỉ khi bucket rỗng).
  * Đường dẫn: `DELETE /<bucket-name>`
  * Ví dụ: `DELETE https://s3.vn-south-1.greennode.ai/demobucket`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location --request DELETE 'https://s3.vn-south-1.greennode.ai/demobucket' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041239Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **GET Bucket (List Objects)**: Liệt kê các đối tượng trong một bucket.
  * Đường dẫn: `GET /<bucket-name>`
  * Ví dụ: `GET https://s3.vn-south-1.greennode.ai/demobucket`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041313Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **HEAD Bucket**: Kiểm tra sự tồn tại và quyền truy cập vào bucket.
  * Đường dẫn: `HEAD /<bucket-name>`
  * Ví dụ: `HEAD https://s3.vn-south-1.greennode.ai/demobucket`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location --head 'https://s3.vn-south-1.greennode.ai/demobucket' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041336Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```

### **2. API Kiểm soát truy cập (Access Control APIs)**

Quản lý quyền truy cập cho các bucket và đối tượng.

* **GET Bucket ACL**: Lấy danh sách quyền kiểm soát truy cập (ACL) của bucket.
  * Đường dẫn: `GET /<bucket-name>?acl`
  * Ví dụ: `GET https://s3.vn-south-1.greennode.ai/demobucket?acl`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket?acl=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041447Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **PUT Bucket ACL**: Thiết lập ACL cho bucket.
  * Đường dẫn: `PUT /<bucket-name>?acl`
  * Ví dụ: `PUT https://s3.vn-south-1.greennode.ai/demobucket?acl`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location --request PUT 'https://s3.vn-south-1.greennode.ai/demobucket?acl=null' \
      --header 'Content-Type: application/xml' \
      --header 'X-Amz-Content-Sha256: beaead3198f7da1e70d03ab969765e0821b24fc913697e929e726aeaebf0eba3' \
      --header 'X-Amz-Date: 20240829T043655Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=content-length;content-type;host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>' \
      --data '<AccessControlPolicy xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
        <Owner>
          <ID>rootuser-092410</ID> <!-- Replace with the bucket owner'\''s canonical user ID -->
          <DisplayName>Demo_user</DisplayName> <!-- Optional: Owner'\''s display name -->
        </Owner>
        <AccessControlList>
          <Grant>
            <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="CanonicalUser">
              <ID>user1-054549</ID> <!-- Replace with the grantee'\''s canonical user ID -->
              <DisplayName>UserA</DisplayName> <!-- Optional: Grantee'\''s display name -->
            </Grantee>
            <Permission>FULL_CONTROL</Permission> <!-- Possible values: FULL_CONTROL, WRITE, WRITE_ACP, READ, READ_ACP -->
          </Grant>
          <Grant>
            <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="Group">
              <URI>http://acs.amazonaws.com/groups/global/AllUsers</URI> <!-- All users -->
            </Grantee>
            <Permission>READ</Permission>
          </Grant>
        </AccessControlList>
      </AccessControlPolicy>
      '
      ```
* **GET Object ACL**: Lấy ACL của một đối tượng.
  * Đường dẫn: `GET /<bucket-name>/<object-key>?acl`
  * Ví dụ: `GET https://s3.vn-south-1.greennode.ai/demobucket/videoplayback.mp4?acl`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket/videoplayback.mp4?acl=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041603Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **PUT Bucket Make Public:** Thiết lập Bucket Public
  * Đường dẫn: `GET /<bucket-name>/?publicAccessBlock`
  * Ví dụ: `PUT https://s3.vn-south-1.greennode.ai/demobucket01/?publicAccessBlock`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location --request PUT 'https://s3.vn-south-1.greennode.ai/demobucket01/?publicAccessBlock=null' \
      --header 'Content-Type: application/xml' \
      --header 'X-Amz-Content-Sha256: beaead3198f7da1e70d03ab969765e0821b24fc913697e929e726aeaebf0eba3' \
      --header 'X-Amz-Date: 20240829T063152Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=content-length;content-type;host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>' \
      --data '<PublicAccessBlockConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
        <BlockPublicAcls>true</BlockPublicAcls>
        <IgnorePublicAcls>true</IgnorePublicAcls>
        <BlockPublicPolicy>true</BlockPublicPolicy>
        <RestrictPublicBuckets>true</RestrictPublicBuckets>
      </PublicAccessBlockConfiguration>'
      ```
* **GET Bucket Make Public:** Lấy thông tin bucket public hay private.
  * Đường dẫn: `GET /<bucket-name>/?publicAccessBlock`
  * Ví dụ: `GET https://s3.vn-south-1.greennode.ai/demobucket01/?publicAccessBlock`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket01/?publicAccessBlock=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T063914Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```

### **3. API Quản Lý Phiên Bản (Versioning)**

Quản lý phiên bản của đối tượng trong bucket.

* **PUT Bucket Versioning**: Bật hoặc tắt tính năng quản lý phiên bản cho bucket.
  * Đường dẫn: `PUT /<bucket-name>?versioning`
  * Ví dụ: `PUT https://s3.vn-south-1.greennode.ai/demobucket?versioning`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location --request PUT 'https://s3.vn-south-1.greennode.ai/demobucket?versioning=null' \
      --header 'Content-Type: application/xml' \
      --header 'X-Amz-Content-Sha256: beaead3198f7da1e70d03ab969765e0821b24fc913697e929e726aeaebf0eba3' \
      --header 'X-Amz-Date: 20240829T041647Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=content-length;content-type;host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>' \
      --data '<VersioningConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
         <Status>Enabled</Status>
      </VersioningConfiguration>'
      ```
* **GET Bucket Versioning**: Kiểm tra trạng thái quản lý phiên bản của bucket.
  * Đường dẫn: `GET /<bucket-name>?versioning`
  * Ví dụ: `GET https://s3.vn-south-1.greennode.ai/demobucket?versioning`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket?versioning=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041708Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **GET Object Versions**: Liệt kê các phiên bản của các đối tượng trong bucket.
  * Đường dẫn: `GET /<bucket-name>?versions`
  * Ví dụ: `GET https://s3.vn-south-1.greennode.ai/demobucket/?versions`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket/?versions=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041846Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```

### **4. API Lifecycle**

Quản lý vòng đời cho bucket và đối tượng:

* **PUT Bucket Lifecycle**: Khởi tạo lifecycle expiration cho một bucket.
  * Đường dẫn: `PUT /<bucket-name>?lifecycle`
  * Ví dụ: `PUT https://s3.vn-south-1.greennode.ai/demobucket?lifecycle`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location --request PUT 'https://s3.vn-south-1.greennode.ai/demobucket?lifecycle=null' \
      --header 'Content-Type: application/xml' \
      --header 'X-Amz-Content-Sha256: beaead3198f7da1e70d03ab969765e0821b24fc913697e929e726aeaebf0eba3' \
      --header 'X-Amz-Date: 20240829T042040Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=content-length;content-type;host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>' \
      --data '<LifecycleConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
          <Rule>
              <Expiration>
                  <Days>1</Days>
              </Expiration>
              <ID>test-lifecyle</ID>
              <Filter>
                  <Prefix>*</Prefix>
              </Filter>
              <Status>Enabled</Status>
          </Rule>
      </LifecycleConfiguration>'
      ```
* **GET Bucket Lifecycle**: Lấy thông tin quy tắc vòng đời của bucket.
  * Đường dẫn: `GET /<bucket-name>?lifecycle`
  * Ví dụ: `GET https://s3.vn-south-1.greennode.ai/demobucket?lifecycle`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket?lifecycle=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042134Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **DELETE Bucket Lifecycle**: Xóa các quy tắc vòng đời đã thiết lập cho bucket.
  * Đường dẫn: `DELETE /<bucket-name>?lifecycle`
  * Ví dụ: `DELETE https://s3.vn-south-1.greennode.ai/demobucket?lifecycle`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location --request DELETE 'https://s3.vn-south-1.greennode.ai/demobucket?lifecycle=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042209Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```

### **5. API CORS**

Quản lý truy cập và sử dụng S3 như một dịch vụ lưu trữ trang web tĩnh.

* **PUT Bucket Website**: Thiết lập bucket như một trang web tĩnh.
  * Đường dẫn: `PUT /<bucket-name>?cors`
  * Ví dụ: `PUT https://s3.vn-south-1.greennode.ai/demobucket?cors`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location --request PUT 'https://s3.vn-south-1.greennode.ai/demobucket?cors=null' \
      --header 'Content-Type: application/xml' \
      --header 'X-Amz-Content-Sha256: beaead3198f7da1e70d03ab969765e0821b24fc913697e929e726aeaebf0eba3' \
      --header 'X-Amz-Date: 20240829T042330Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=content-length;content-type;host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>' \
      --data '<CORSConfiguration>
        <CORSRule>
          <AllowedOrigin>*</AllowedOrigin> <!-- Allows all origins -->
          <AllowedMethod>GET</AllowedMethod> <!-- Allows the GET HTTP method -->
          <AllowedMethod>POST</AllowedMethod> <!-- Allows the POST HTTP method -->
          <AllowedMethod>PUT</AllowedMethod> <!-- Allows the PUT HTTP method -->
          <AllowedMethod>DELETE</AllowedMethod> <!-- Allows the DELETE HTTP method -->
          <AllowedHeader>*</AllowedHeader> <!-- Allows all headers in requests -->
          <MaxAgeSeconds>3000</MaxAgeSeconds> <!-- Cache the response for preflight requests for 3000 seconds -->
          <ExposeHeader>x-amz-request-id</ExposeHeader> <!-- Exposes the x-amz-request-id header to the client -->
        </CORSRule>
      </CORSConfiguration>
      '
      ```
* **GET Bucket Website**: Lấy cấu hình trang web của bucket.
  * Đường dẫn: `GET /<bucket-name>?cors`
  * Ví dụ: `GET https://s3.vn-south-1.greennode.ai/demobucket?cors`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket?cors=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042406Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **DELETE Bucket Website**: Xóa cấu hình trang web của bucket.
  * Đường dẫn: `DELETE /<bucket-name>?website`
  * Ví dụ: `DELETE https://s3.vn-south-1.greennode.ai/demobucket?cors`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location --request DELETE 'https://s3.vn-south-1.greennode.ai/demobucket?cors=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042453Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```

***

### **6. API Object Locked**

{% hint style="info" %}
**Chú ý:**

* Để thiết lập Object Locked cho một bucket, khi khởi tạo bucket, bạn cần thêm parameter **x-amz-bucket-object-lock-enabled = true**.
{% endhint %}

Thiết lập Object Locked thông qua API.

* **Update Object Locked Configuration:** Được sử dụng để tải lên các đối tượng vào một bucket.
  * Đường dẫn: `PUT /<bucket-name>?object-lock`
  * Ví dụ: `PUT https://s3.vn-south-1.greennode.ai/demoobjectlocked?object-lock`
  *   Hoặc Curl tạo qua lệnh:

      ```
      curl --location --request PUT 'https://s3.vn-south-1.greennode.ai/demoobjectlocked?object-lock=null' \
      --header 'Content-MD5: frQ6AD8WUb/ZlO+2+AKIlw==' \
      --header 'X-Amz-Content-Sha256: beaead3198f7da1e70d03ab969765e0821b24fc913697e929e726aeaebf0eba3' \
      --header 'X-Amz-Date: 20240829T085503Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=content-length;content-md5;content-type;host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>' \
      --data '<ObjectLockConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/"> 
          <ObjectLockEnabled>Enabled</ObjectLockEnabled>
          <Rule>
              <DefaultRetention> 
                  <Mode>COMPLIANCE</Mode>
                  <Days>1</Days>
              </DefaultRetention>
          </Rule>
      </ObjectLockConfiguration>'
      ```

***

## Làm việc với Object

Đây là những API cơ bản để thao tác với các đối tượng (tệp tin) trong S3.

* **PUT Object**: Được sử dụng để tải lên các đối tượng vào một bucket.
  * Đường dẫn: `PUT /<bucket-name>/<object-key>`
  * Ví dụ: `PUT https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location --request PUT 'https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt' \
      --header 'Content-MD5: h6xLdLBQrPaV94Ve6q8WPQ==' \
      --header 'Content-Type: text/plain' \
      --header 'X-Amz-Content-Sha256: beaead3198f7da1e70d03ab969765e0821b24fc913697e929e726aeaebf0eba3' \
      --header 'X-Amz-Date: 20240829T042534Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=content-length;content-md5;content-type;host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>' \
      --data 'datatest'
      ```
* **GET Object**: Lấy một đối tượng từ S3.
  * Đường dẫn: `GET /<bucket-name>/<object-key>`
  * Ví dụ: `GET https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042558Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **DELETE Object**: Xóa một đối tượng khỏi S3.
  * Đường dẫn: `DELETE /<bucket-name>/<object-key>`
  * Ví dụ: `DELETE https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location --request DELETE 'https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt' \
      --header 'x-amz-bypass-governance-retention: true' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042811Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-bypass-governance-retention;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```

**Chú ý:**

* Để xóa một object version, bạn cần thêm param versionId vào API này. Ví dụ, để xóa object test.txt có version-id = "z3-o0S5HEC6-XsjEjuHoRwoE-F6X1IF", bạn có thể curl theo lệnh:

```
curl --location --request DELETE 'https://s3.vn-south-1.greennode.ai/demobucket/test.txt?versionId=z3-o0S5HEC6-XsjEjuHoRwoE-F6X1IF' \
--header 'x-amz-bypass-governance-retention: true' \
--header 'versionId: z3-o0S5HEC6-XsjEjuHoRwoE-F6X1IF' \
--header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
--header 'X-Amz-Date: 20240911T065412Z' \
--header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240911/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-bypass-governance-retention;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
```

* **HEAD Object**: Truy vấn metadata của đối tượng mà không cần tải về nội dung.
  * Đường dẫn: `HEAD /<bucket-name>/<object-key>`
  * Ví dụ: `HEAD https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt`
  *   Hoặc Curl qua lệnh:

      ```
      curl --location --head 'https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042639Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **COPY Object**: Sao chép một đối tượng từ một vị trí S3 này sang một vị trí khác.
  * Request: `PUT /<destination-bucket>/<destination-object-key>` với header `x-amz-copy-source`.
  * Ví dụ: `PUT https://s3.vn-south-1.greennode.ai/demobucket01/demoobject.txt`
  * Hoặc Curl qua lệnh:

```
curl --location --request PUT 'https://s3.vn-south-1.greennode.ai/demobucket01/demoobject.txt' \
--header 'x-amz-copy-source: /demobucket/demoobject.txt' \
--header 'x-amz-object-lock-legal-hold: OFF' \
--header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
--header 'X-Amz-Date: 20240829T040428Z' \
--header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-copy-source;x-amz-date;x-amz-object-lock-legal-hold, Signature=<SIGNATURE>'
```
