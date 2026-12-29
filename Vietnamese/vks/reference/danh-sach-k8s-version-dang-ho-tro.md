# Danh sách K8S version đang hỗ trợ

## Phiên bản dùng để tạo cluster mới

| K8S version | Region HCM | Region HAN | Ghi chú |
|---|---|---|---|
| `v1.37.4-vks.1797822000` | Có | Chưa hỗ trợ | Chỉ trên hạ tầng VKS mới, chỉ Multi-AZ |
| `v1.36.8-vks.1797822000` | Có | Chưa hỗ trợ | Chỉ trên hạ tầng VKS mới, chỉ Multi-AZ |
| `v1.35.12-vks.1797822000` | Có | Chưa hỗ trợ | Chỉ trên hạ tầng VKS mới, chỉ Multi-AZ |
| `v1.34.13` | Có | Có | |
| `v1.33.13-vks.1796983200` | Có | Có | |
| `v1.32.9-vks.1779266460` | Có | Có | |

Phiên bản bạn chọn được phụ thuộc vào hạ tầng mà tài khoản được cấp. Để xem đúng danh sách của tài khoản, mở màn hình tạo cluster trên VKS Portal hoặc chạy `grn vks list-cluster-versions`.

## Phiên bản đã ngừng tạo mới

Cluster đang chạy các phiên bản này vẫn hoạt động bình thường.

| K8S version | Ngừng tạo mới từ |
|---|---|
| `v1.31.13-vks.1779266460` | 23/12/2026 |
| `v1.30.10-vks.1746550800` | 14/12/2026 |

Để chuyển sang phiên bản mới hơn, xem [Upgrade Kubernetes Version](../upgrade-kubernetes-version/).
