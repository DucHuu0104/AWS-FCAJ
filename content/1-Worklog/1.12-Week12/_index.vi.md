---
title: "Worklog Tuần 12"
weight: 2
chapter: false
pre: " <b> 1.12. </b> "
---

### MỤC TIÊU TUẦN 12

- Lập kế hoạch chuyển RAG lên AWS với Amazon RDS for PostgreSQL, pgvector và Amazon Bedrock.
- Khai báo hạ tầng có thể triển khai lại bằng Terraform và thực hành quản trị tài nguyên với IAM.
- Thiết lập giám sát mạng và ứng dụng với VPC Flow Logs, Grafana và CloudWatch.

### CÔNG VIỆC TUẦN 12

| Thứ | Công việc | Start Date | Completion Date | Tài liệu tham khảo |
| :---: | --- | :------------- | :------------------ | --- |
| 2 | Lập kế hoạch di chuyển RAG lên AWS<br>- Phác thảo phương án đưa dữ liệu, embedding và tìm kiếm văn bản sang PostgreSQL kết hợp pgvector.<br>- Xác định những thành phần cần gọi mô hình ngôn ngữ thông qua Amazon Bedrock. | 07/12/2026 | 07/12/2026 | [Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/)<br>[pgvector](https://github.com/pgvector/pgvector)<br>[Amazon Bedrock](https://aws.amazon.com/bedrock/) |
| 3 | Lab 30–32 — IAM, log mạng và Grafana<br>- Thực hành thiết lập giới hạn IAM theo region, loại EC2 instance và cấu hình ổ đĩa EBS.<br>- Kích hoạt VPC Flow Logs để phân tích lưu lượng mạng, đồng thời tạo bảng giám sát chỉ số AWS mẫu bằng Grafana. | 08/12/2026 | 09/12/2026 | [Lab 30 — Quản trị IAM](https://000064.awsfcaj.com/vi/1-preparation/)<br>[Lab 31 — VPC Flow Logs](https://000074.awsfcaj.com/vi/1-introduce/)<br>[Lab 32 — Grafana](https://000029.awsfcaj.com/vi/1-introduce/) |
| 5 | Dự kiến — Triển khai với Terraform<br>- Mô tả hạ tầng RAG bằng Terraform và xem xét kế hoạch trước bước triển khai.<br>- Xác minh khả năng kết nối, truy xuất dữ liệu và gọi mô hình trong môi trường AWS. | 10/12/2026 | 10/12/2026 | [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)<br>[Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/) |
| 6 | Dự kiến — Lab 33 về CloudWatch<br>- Nghiên cứu biểu thức chỉ số, Logs Insights và cách dùng bộ lọc chỉ số.<br>- Thiết lập cảnh báo cùng dashboard phục vụ chẩn đoán sự cố sau triển khai. | 11/12/2026 | 11/12/2026 | [Lab 33 — CloudWatch](https://000036.awsfcaj.com/vi/1-introduce/) |
| 7 | Dự kiến ôn tập — Quản trị tài nguyên<br>- Xem xét các giới hạn IAM cần áp dụng để quản lý việc khởi tạo tài nguyên khi thử nghiệm. | 12/12/2026 | 12/12/2026 | [Lab 30](https://000064.awsfcaj.com/vi/1-preparation/) |
| 7 | Dự kiến ôn tập — Kiểm tra trước khi hoàn tất di chuyển<br>- Rà soát thay đổi Terraform, đối chiếu câu trả lời RAG mẫu và xem các chỉ số giám sát trước khi đánh giá hệ thống đã sẵn sàng. | 12/12/2026 | 12/12/2026 | [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)<br>[Lab 33](https://000036.awsfcaj.com/vi/1-introduce/) |

### KẾT QUẢ CẦN ĐẠT TRONG TUẦN 12

1. Kiểm chứng kiến trúc RAG trên AWS với PostgreSQL và pgvector để truy xuất, Bedrock để sinh câu trả lời.
2. Mô tả cách triển khai lại hạ tầng bằng Terraform và giới hạn quyền tạo tài nguyên.
3. Phân biệt thông tin cần xem trong VPC Flow Logs, Grafana và CloudWatch khi xảy ra lỗi.
