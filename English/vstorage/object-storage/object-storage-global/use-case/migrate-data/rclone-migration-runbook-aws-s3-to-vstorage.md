# \[Rclone] Migration Runbook – AWS S3 to vStorage

## 1. Objective

This document describes how to migrate all objects of an AWS S3 bucket to vStorage with rclone, following the list → split → copy → verify method.

## 2. Preparation

• Install rclone:

`curl https://rclone.org/install.sh | sudo bash`

• Configure AWS S3:

```
rclone config
provider = AWS
region = ap-southeast-1
```

• Configure vStorage:

```
rclone config
provider = Other
endpoint = https://s3.vn-south-1.greennode.ai
force_path_style = true
```

## 3. List all objects

`rclone ls aws:bucketA >> object_path_full.txt &`

## 4. Split the file

```
split -l 10000000 -d -a 2 object_path_full.txt "chunk_"
for f in chunk_*; do mv "$f" "$f.txt"; done
```

## 5. Prepare the file paths

`awk '{print $2}' chunk_00.txt > new_chunk_00.txt`

## 6. Migration

`rclone copy -M -P --transfers 16 --checkers 16 --files-from-raw new_chunk_00.txt aws:bucketA/ vng:bucketB/`

## 7. Verify

`rclone check -M -P --files-from-raw new_chunk_00.txt aws:bucketA/ vng:bucketB/`

## 8. Error Handling

• HTTP 429: reduce the number of transfers

• HTTP 500: retry

• Missing object: verify again
