---
title: "Worklog Tuần 7"
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

*   Tìm hiểu về kiến trúc và các khái niệm cơ bản của Kubernetes.
*   Học cách triển khai và quản lý ứng dụng trên Amazon EKS.
*   Xây dựng một pipeline CI/CD hoàn chỉnh để tự động hóa việc triển khai lên EKS.

### Công việc đã thực hiện trong tuần:
| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| 2 | Rà soát và điều chỉnh các chi tiết kiến trúc.<br>Nghiên cứu tài liệu lab 126:<br>- Tìm hiểu cách khởi tạo cluster, worker node và kiến trúc quản lý.<br>- Nắm các khái niệm Pod, Deployment, DaemonSet cùng cách Kubernetes tổ chức container.<br>- Tìm hiểu quy trình deploy micro-services trên EKS. | 02/11/2026 | 03/11/2026 | <https://000126.awsfcaj.com/> |
| 4 | Trao đổi cùng team dự án để:<br>- Chốt nguồn dữ liệu và định dạng sử dụng.<br>- Kiểm thử tính năng và khắc phục lỗi.<br>- Xác định luồng user. | 04/11/2026 | 04/11/2026 | |
| 5 | Hoàn tất lab 62:<br>- Khởi tạo cluster Kubernetes trên Amazon EKS.<br>- Kết hợp AWS CodePipeline + AWS CodeBuild + GitHub để xây dựng pipeline CI/CD: khi xuất hiện commit mới, tự động build container, push image và deploy lên EKS.<br>- Thiết lập RBAC để cấp quyền deploy vào cluster cho CodeBuild/CodePipeline. | 05/11/2026 | 05/11/2026 | <https://000062.awsfcaj.com/> |
| 6 | Tham dự buổi họp team hằng tuần và cập nhật tiến độ thực hiện. | 06/11/2026 | 06/11/2026 | |

### Kết quả đạt được trong tuần 7:

*   **Kiến thức chuyên sâu về Kubernetes:** Đã nắm vững các khái niệm cốt lõi của Kubernetes và kiến trúc của Amazon EKS thông qua việc nghiên cứu lý thuyết (Lab 126).
*   **Kỹ năng triển khai CI/CD trên EKS:** Xây dựng thành công một pipeline CI/CD hoàn chỉnh, tự động hóa toàn bộ quy trình từ build, push image đến deploy ứng dụng lên EKS, tích hợp với GitHub, CodePipeline và CodeBuild (Lab 62).
*   **Dự án:** Đã thống nhất được các chi tiết quan trọng về dữ liệu và luồng người dùng, đồng thời tiến hành kiểm thử và sửa lỗi cho các tính năng đã phát triển.
*   **Chuẩn bị cho Ôn tập:** Bắt đầu hệ thống hóa kiến thức và chuẩn bị tài liệu cho kỳ ôn tập giữa kỳ.
