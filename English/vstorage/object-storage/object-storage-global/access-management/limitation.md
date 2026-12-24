# Limitation

When managing access in the Global Region, note the following limitations:

1. **Object Lock Governance mode is not supported.** Use **Compliance** mode or **Legal Hold** instead.
2. **Bucket Policy does not accept IAM User Accounts or Service Accounts as principals.** You can only specify other vStorage accounts, by their vStorage principal ID. To authorize IAM User Accounts and Service Accounts, use IAM Policy.
3. **S3 keys cannot be created on vStorage Portal or through vStorage API.** Create them and assign their permissions on [vIAM](https://iam.console.greennode.ai/vstorage-credentials/s3).
4. **Request conditions in IAM Policy are not evaluated for S3 keys.** An **Allow** permission that has a condition is not granted to the S3 key, and a **Deny** permission that has a condition always applies.
5. **Temporary credentials cannot cover a whole bucket.** They always require an object prefix.
