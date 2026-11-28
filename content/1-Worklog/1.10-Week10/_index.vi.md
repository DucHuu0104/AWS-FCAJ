---
title: "Worklog Tuần 10"
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### MỤC TIÊU TUẦN 10

- Thiết kế backend kết hợp tìm kiếm theo từ khóa và theo ngữ nghĩa.
- Thực hành kết nối Amazon S3, AWS Lambda, DynamoDB và API Gateway.
- Tự động hóa triển khai serverless bằng AWS CodePipeline và dùng CloudWatch, X-Ray để tìm nguyên nhân lỗi.

### CÔNG VIỆC TUẦN 10

| Thứ | Công việc | Start Date | Completion Date | Tài liệu tham khảo |
| :---: | --- | :------------- | :------------------ | --- |
| 2 | Thiết kế Hybrid Search<br>- Nghiên cứu hai cách truy xuất bằng từ khóa và vector.<br>- Mô tả cách từng bộ truy xuất tạo danh sách kết quả ứng viên và cách backend tổng hợp các danh sách đó. | 23/11/2026 | 24/11/2026 | [Bài nghiên cứu Hybrid Search](https://arxiv.org/pdf/2408.09236)<br>[Hybrid Search trên OpenSearch](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/) |
| 3 | Lab 22 — Lambda, S3 và DynamoDB<br>- Thiết lập xử lý sự kiện S3 bằng Lambda để thay đổi kích thước ảnh.<br>- Thực hành đưa bản ghi từ Lambda vào DynamoDB, rà soát quyền thực thi và dọn tài nguyên sau khi kiểm thử. | 24/11/2026 | 24/11/2026 | [Lab 22](https://000078.awsfcaj.com/en/1-introduce/) |
| 4 | Lab 23 — Kết nối frontend với API Gateway<br>- Đưa frontend mẫu lên môi trường triển khai và xây dựng API sử dụng Lambda để đọc, ghi, xóa bản ghi DynamoDB.<br>- Thiết lập CORS, sau đó thử gọi API qua Postman và frontend. | 25/11/2026 | 25/11/2026 | [Lab 23](https://000079.awsfcaj.com/en/1-introduce/) |
| 5 | Họp nhóm và rà soát Workshop<br>- Trao đổi với team để rà soát yêu cầu Workshop và thống nhất luồng thực hành chính.<br>- Kiểm tra kết quả ban đầu và thảo luận các vướng mắc với team.<br>- Rà soát lần cuối các phần triển khai, kiến trúc và tài liệu hướng dẫn thực hành.<br>- Chạy demo luồng chính, ghi nhận góp ý và hoàn thiện những điều chỉnh còn lại. | 26/11/2026 | 26/11/2026 | [Hướng dẫn Workshop]({{< relref "/5-Workshop" >}}) |
| 6 | Lab 24–25 — CI/CD và giám sát serverless<br>- Xây dựng pipeline từ kho mã nguồn cho backend AWS SAM và frontend, rồi xác minh một lượt triển khai.<br>- Kiểm tra lỗi thông qua log, chỉ số và cảnh báo CloudWatch; sử dụng X-Ray để theo dõi luồng yêu cầu. | 27/11/2026 | 27/11/2026 | [Lab 24 — CodePipeline](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)<br>[Lab 25 — CloudWatch và X-Ray](https://000085.awsfcaj.com/en/1-preparation/) |
| 7 | Ôn tập bổ sung — Kết quả truy xuất<br>- Đối chiếu kết quả của truy vấn dùng từ khóa chính xác và truy vấn diễn đạt lại để nhận biết tình huống phù hợp với từng cách tìm kiếm. | 28/11/2026 | 28/11/2026 | [Hybrid Search trên OpenSearch](https://aws.amazon.com/vi/blogs/big-data/hybrid-search-with-amazon-opensearch-service/) |
| 7 | Ôn tập bổ sung — Triển khai và truy vết<br>- Xem lại lượt chạy pipeline và xác định những log, trace cần kiểm tra khi yêu cầu phát sinh lỗi. | 28/11/2026 | 28/11/2026 | [Lab 24](https://000084.awsfcaj.com/en/2-build-sam-pipeline/)<br>[Lab 25](https://000085.awsfcaj.com/en/1-preparation/) |

### KẾT QUẢ CẦN ĐẠT TRONG TUẦN 10

1. Giải thích vai trò của từ khóa và ngữ nghĩa trong một nguyên mẫu Hybrid Search.
2. Kết nối frontend với backend serverless, gồm cấu hình CORS tại API Gateway.
3. Mô tả cách một commit đi qua CodePipeline và cách dùng CloudWatch, X-Ray để chẩn đoán lỗi ứng dụng.
4. Hoàn thành Workshop.
