# API Developers

Object Storage (Global) provides a range of APIs for managing data and interacting with your cloud storage resources. Here is a summary of the main types of APIs we provide:

* **vStorage API:** you can use **Service Account** to authenticate and work with **projects, buckets, objects, reports** via API.
* **S3 API** : you can use **S3 keys** to authenticate and work with **buckets and objects** via API.

## vStorage API - Authentication <a href="#vstorage-api-authentication" id="vstorage-api-authentication"></a>

Follow the steps below to work with vStorage via Service Account

1. Log in to [https://vstorage-global.console.greennode.ai](https://vstorage-global.console.greennode.ai/storage/list)
2. Select the Integration folder **.**
3. **Select the vStorage API** icon .
4. In the **Authentication** section , you need to fill in the necessary information to configure your vStorage API including:
   1. Enter the **Client ID** . A **Client ID** is a string of characters used by the Service API to identify your application, and is also used to construct the "authorization URL" displayed to the user. You can create and manage **Client IDs** through the vIAM system. The **Client ID** is automatically generated when you create a new **Service Account** .
   2. Enter the **Client Secret** corresponding to the **Client ID** you just entered. The Client ID and Client Secret pair are created and managed by you through the vIAM system. You can select [Click here to manage your Client ID.](https://iam.console.greennode.ai/service-accounts) so we can navigate you to the vIAM system and in detail the Service Account management screens.
5. Once you've finished selecting your **authentication** configuration , select **Authentication** to go to the Configuration screen **. Here you can use the vStorage APIs directly, or you can use the API via Postman** . You can always come back here to change your **Authorization** information , then select **Authentication** again to update the S3 Rest API list with your new parameters.

<figure><img src="../../../.gitbook/assets/image (563).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (564).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (565).png" alt=""><figcaption></figcaption></figure>

## vStorage API - Differences in the Global Region <a href="#global-api" id="global-api"></a>

The vStorage API host of the Global Region is `api.vstorage.greennode.ai`.

### List zones <a href="#zones" id="zones"></a>

```bash
curl 'https://api.vstorage.greennode.ai/api/v1/zones' \
  -H 'Authorization: Bearer <access_token>'
```

### Choose a zone when creating a project <a href="#create-project-zone" id="create-project-zone"></a>

`POST /api/v1/projects` accepts an additional `zoneName` parameter. Use a `zoneName` returned by the API above. If you leave it blank, the default zone is used.

### Create temporary credentials <a href="#sts-credentials" id="sts-credentials"></a>

Use `POST /api/v1/users/sts_credentials`. See [Temporary credentials](access-management/temporary-credentials.md#api).

### Create a pre-signed upload URL <a href="#upload-tempurls" id="upload-tempurls"></a>

`contentType` is required when you call `POST /api/v1/projects/{project_id}/buckets/{bucket}/objects/{object}/upload_tempurls`. It is part of the signature, so the upload request must send exactly the same `Content-Type` header:

```bash
curl -X POST 'https://api.vstorage.greennode.ai/api/v1/projects/<project-id>/buckets/<bucket-name>/objects/photo.png/upload_tempurls' \
  -H 'Authorization: Bearer <access_token>' \
  -H 'Content-Type: application/json' \
  -d '{"timeExpire": 3600, "contentType": "image/png"}'

curl -X PUT '<pre-signed-url>' -H 'Content-Type: image/png' --data-binary @photo.png
```

`timeExpire` is in seconds; a pre-signed URL is valid for at most 7 days.

## S3 API - Authentication <a href="#authentication" id="authentication"></a>

* Type: AWS Signature
* Access Key: created on vIAM, see [Working with S3 Keys](access-management/working-with-s3-keys.md).
* Secret Key: created on vIAM, see [Working with S3 Keys](access-management/working-with-s3-keys.md).
* Region: `vn-south-1`
* Endpoint: [https://s3.vn-south-1.greennode.ai](https://s3.vn-south-1.greennode.ai/)

For example:

<figure><img src="../../../.gitbook/assets/image (571).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (572).png" alt=""><figcaption></figcaption></figure>

***

## Working with Bucket <a href="#lam-viec-voi-bucket" id="lam-viec-voi-bucket"></a>

These APIs allow you to manage buckets.

### 1. Basic APIs <a href="#id-1.-nhung-api-co-ban" id="id-1.-nhung-api-co-ban"></a>

*   **Create Bucket** : Create a new bucket.

    * Path: `PUT /<bucket-name>`
    * For example: `PUT https://s3.vn-south-1.greennode.ai/demobucket`
    * Or Curl via command:

    ```
    curl --location --request PUT 'https://s3.vn-south-1.greennode.ai/demobucket' \
    --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
    --header 'X-Amz-Date: 20240829T041014Z' \
    --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
    ```
*   **List Buckets** : List all buckets belonging to the user.

    * Path: `GET /`
    * For example: `GET https://s3.vn-south-1.greennode.ai/`
    * Or Curl via command:

    ```
    curl --location 'https://s3.vn-south-1.greennode.ai/' \
    --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
    --header 'X-Amz-Date: 20240829T041050Z' \
    --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
    ```
* **Delete Bucket** : Delete a bucket (only if the bucket is empty).
  * Path: `DELETE /<bucket-name>`
  * For example: `DELETE https://s3.vn-south-1.greennode.ai/demobucket`
  *   Or Curl via command:

      ```
      curl --location --request DELETE 'https://s3.vn-south-1.greennode.ai/demobucket' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041239Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **GET Bucket (List Objects)** : List objects in a bucket.
  * Path: `GET /<bucket-name>`
  * For example: `GET https://s3.vn-south-1.greennode.ai/demobucket`
  *   Or Curl via command:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041313Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **HEAD Bucket** : Check for existence and access to bucket.
  * Path: `HEAD /<bucket-name>`
  * For example: `HEAD https://s3.vn-south-1.greennode.ai/demobucket`
  *   Or Curl via command:

      ```
      curl --location --head 'https://s3.vn-south-1.greennode.ai/demobucket' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041336Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```

### **2. Access Control APIs** <a href="#id-2.-api-kiem-soat-truy-cap-access-control-apis" id="id-2.-api-kiem-soat-truy-cap-access-control-apis"></a>

Manage access rights for buckets and objects.

* **GET Bucket ACL** : Get the bucket's access control list (ACL).
  * Path: `GET /<bucket-name>?acl`
  * For example: `GET https://s3.vn-south-1.greennode.ai/demobucket?acl`
  *   Or Curl via command:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket?acl=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041447Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **PUT Bucket ACL** : Set ACL for bucket.
  * Path: `PUT /<bucket-name>?acl`
  * For example: `PUT https://s3.vn-south-1.greennode.ai/demobucket?acl`
  *   Or Curl via command:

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
* **GET Object ACL** : Get the ACL of an object.
  * Path: `GET /<bucket-name>/<object-key>?acl`
  * For example: `GET https://s3.vn-south-1.greennode.ai/demobucket/videoplayback.mp4?acl`
  *   Or Curl via command:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket/videoplayback.mp4?acl=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041603Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **PUT Bucket Make Public:** Set up a Public Bucket
  * Path: `GET /<bucket-name>/?publicAccessBlock`
  * For example: `PUT https://s3.vn-south-1.greennode.ai/demobucket01/?publicAccessBlock`
  *   Or Curl via command:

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
* **GET Bucket Make Public:** Get public or private bucket information.
  * Path: `GET /<bucket-name>/?publicAccessBlock`
  * For example: `GET https://s3.vn-south-1.greennode.ai/demobucket01/?publicAccessBlock`
  *   Or Curl via command:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket01/?publicAccessBlock=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T063914Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```

### **3. Versioning API** <a href="#id-3.-api-quan-ly-phien-ban-versioning" id="id-3.-api-quan-ly-phien-ban-versioning"></a>

Manage versions of objects in buckets.

* **PUT Bucket Versioning** : Enable or disable versioning for the bucket.
  * Path: `PUT /<bucket-name>?versioning`
  * For example: `PUT https://s3.vn-south-1.greennode.ai/demobucket?versioning`
  *   Or Curl via command:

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
* **GET Bucket Versioning** : Check the bucket versioning status.
  * Path: `GET /<bucket-name>?versioning`
  * For example: `GET https://s3.vn-south-1.greennode.ai/demobucket?versioning`
  *   Or Curl via command:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket?versioning=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041708Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **GET Object Versions** : List versions of objects in the bucket.
  * Path: `GET /<bucket-name>?versions`
  * For example: `GET https://s3.vn-south-1.greennode.ai/demobucket/?versions`
  *   Or Curl via command:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket/?versions=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T041846Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```

### **4. API Lifecycle** <a href="#id-4.-api-lifecycle" id="id-4.-api-lifecycle"></a>

Lifecycle management for buckets and objects:

* **PUT Bucket Lifecycle** : Initializes lifecycle expiration for a bucket.
  * Path: `PUT /<bucket-name>?lifecycle`
  * For example: `PUT https://s3.vn-south-1.greennode.ai/demobucket?lifecycle`
  *   Or Curl via command:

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
* **GET Bucket Lifecycle** : Get bucket lifecycle rule information.
  * Path: `GET /<bucket-name>?lifecycle`
  * For example: `GET https://s3.vn-south-1.greennode.ai/demobucket?lifecycle`
  *   Or Curl via command:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket?lifecycle=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042134Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **DELETE Bucket Lifecycle** : Deletes the lifecycle rules set for the bucket.
  * Path: `DELETE /<bucket-name>?lifecycle`
  * For example: `DELETE https://s3.vn-south-1.greennode.ai/demobucket?lifecycle`
  *   Or Curl via command:

      ```
      curl --location --request DELETE 'https://s3.vn-south-1.greennode.ai/demobucket?lifecycle=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042209Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```

### **5. CORS API** <a href="#id-5.-api-cors" id="id-5.-api-cors"></a>

Manage access and use S3 as a static website hosting service.

* **PUT Bucket Website** : Set up the bucket as a static website.
  * Path: `PUT /<bucket-name>?cors`
  * For example: `PUT https://s3.vn-south-1.greennode.ai/demobucket?cors`
  *   Or Curl via command:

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
* **GET Bucket Website** : Get the bucket's website configuration.
  * Path: `GET /<bucket-name>?cors`
  * For example: `GET https://s3.vn-south-1.greennode.ai/demobucket?cors`
  *   Or Curl via command:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket?cors=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042406Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **DELETE Bucket Website** : Deletes the bucket's website configuration.
  * Path: `DELETE /<bucket-name>?website`
  * For example: `DELETE https://s3.vn-south-1.greennode.ai/demobucket?cors`
  *   Or Curl via command:

      ```
      curl --location --request DELETE 'https://s3.vn-south-1.greennode.ai/demobucket?cors=null' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042453Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```

***

### **6. API Object Locked**

{% hint style="info" %}
**Attention:**

* To set Object Locked for a bucket, when initializing the bucket, you need to add the parameter **x-amz-bucket-object-lock-enabled = true**
{% endhint %}

Set Object Locked via API.

* **Update Object Locked Configuration:** Used to upload objects into a bucket.
  * Path: `PUT /<bucket-name>?object-lock`
  * For example: `PUT https://s3.vn-south-1.greennode.ai/demoobjectlocked?object-lock`
  *   Or Curl via command:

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

## Working with Objects <a href="#lam-viec-voi-object" id="lam-viec-voi-object"></a>

These are the basic APIs for manipulating objects (files) in S3.

* **PUT Object** : Used to upload objects into a bucket.
  * Path: `PUT /<bucket-name>/<object-key>`
  * For example: `PUT https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt`
  *   Or Curl via command:

      ```
      curl --location --request PUT 'https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt' \
      --header 'Content-MD5: h6xLdLBQrPaV94Ve6q8WPQ==' \
      --header 'Content-Type: text/plain' \
      --header 'X-Amz-Content-Sha256: beaead3198f7da1e70d03ab969765e0821b24fc913697e929e726aeaebf0eba3' \
      --header 'X-Amz-Date: 20240829T042534Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=content-length;content-md5;content-type;host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>' \
      --data 'datatest'
      ```
* **GET Object** : Get an object from S3.
  * Path: `GET /<bucket-name>/<object-key>`
  * For example: `GET https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt`
  *   Or Curl via command:

      ```
      curl --location 'https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042558Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **DELETE Object** : Delete an object from S3.
  * Path: `DELETE /<bucket-name>/<object-key>`
  * For example: `DELETE https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt`
  *   Or Curl via command:

      ```
      curl --location --request DELETE 'https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt' \
      --header 'x-amz-bypass-governance-retention: true' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042811Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-bypass-governance-retention;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```

**Attention:**

* To delete a version object, you need to add the versionId param to this API. For example, to delete the test.txt object with version-id = "z3-o0S5HEC6-XsjEjuHoRwoE-F6X1IF", you can curl the following command:

```
curl --location --request DELETE 'https://s3.vn-south-1.greennode.ai/demobucket/test.txt?versionId=z3-o0S5HEC6-XsjEjuHoRwoE-F6X1IF' \
--header 'x-amz-bypass-governance-retention: true' \
--header 'versionId: z3-o0S5HEC6-XsjEjuHoRwoE-F6X1IF' \
--header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
--header 'X-Amz-Date: 20240911T065412Z' \
--header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240911/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-bypass-governance-retention;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
```

* **HEAD Object** : Query object metadata without downloading content.
  * Path: `HEAD /<bucket-name>/<object-key>`
  * For example: `HEAD https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt`
  *   Or Curl via command:

      ```
      curl --location --head 'https://s3.vn-south-1.greennode.ai/demobucket/demoobject.txt' \
      --header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
      --header 'X-Amz-Date: 20240829T042639Z' \
      --header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date, Signature=<SIGNATURE>'
      ```
* **COPY Object** : Copy an object from one S3 location to another.
  * Request: `PUT /<destination-bucket>/<destination-object-key>` with the `x-amz-copy-source` header.
  * For example: `PUT https://s3.vn-south-1.greennode.ai/demobucket01/demoobject.txt`
  * Or Curl via command:

```
curl --location --request PUT 'https://s3.vn-south-1.greennode.ai/demobucket01/demoobject.txt' \
--header 'x-amz-copy-source: /demobucket/demoobject.txt' \
--header 'x-amz-object-lock-legal-hold: OFF' \
--header 'X-Amz-Content-Sha256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855' \
--header 'X-Amz-Date: 20240829T040428Z' \
--header 'Authorization: AWS4-HMAC-SHA256 Credential=<ACCESS_KEY>/20240829/<REGION>/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-copy-source;x-amz-date;x-amz-object-lock-legal-hold, Signature=<SIGNATURE>'
```
