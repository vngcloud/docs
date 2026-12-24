# Hạn chế

Khi quản lý truy cập tại Region Global, bạn cần lưu ý một số hạn chế sau:

1. **Không hỗ trợ Object Lock mode Governance.** Bạn có thể sử dụng mode **Compliance** hoặc **Legal Hold** để thay thế.
2. **Bucket Policy không chấp nhận principal là IAM User Account hoặc Service Account.** Bạn chỉ có thể chỉ định các tài khoản vStorage khác thông qua vStorage principal ID. Để phân quyền cho IAM User Account và Service Account, hãy sử dụng IAM Policy.
3. **Không thể khởi tạo S3 key trên vStorage Portal hoặc qua vStorage API.** Hãy khởi tạo và phân quyền S3 key trên [vIAM](https://iam.console.greennode.ai/vstorage-credentials/s3).
4. **Request conditions trong IAM Policy không được xét đối với S3 key.** Quyền **Allow** có kèm điều kiện sẽ không được cấp cho S3 key, còn quyền **Deny** có kèm điều kiện sẽ luôn được áp dụng.
5. **Temporary credentials không thể cấp cho toàn bộ bucket.** Bạn luôn phải chỉ định một object prefix.
