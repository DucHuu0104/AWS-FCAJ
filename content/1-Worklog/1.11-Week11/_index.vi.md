---
title: "Worklog Tuần 11"
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### MỤC TIÊU TUẦN 11

- Kết nối Hybrid Search với mô hình ngôn ngữ để xây dựng luồng hỏi đáp RAG.
- Thực hành triển khai ứng dụng serverless bằng AWS SAM.
- Chuẩn bị dữ liệu và triển khai XGBoost trên SageMaker, đồng thời tìm hiểu công cụ lập trình AI trong VS Code.

### CÔNG VIỆC TUẦN 11

| Thứ | Công việc | Start Date | Completion Date | Tài liệu tham khảo |
| :---: | --- | :------------- | :------------------ | --- |
| 2 | Tích hợp Hybrid Search vào RAG<br>- Phác thảo phương án chuyển các đoạn tài liệu liên quan từ bộ truy xuất đến mô hình.<br>- Xây dựng thiết kế luồng chat sử dụng những đoạn này để trả lời câu hỏi bằng ngôn ngữ tự nhiên. | 30/11/2026 | 30/11/2026 | [Bài nghiên cứu RAG](https://arxiv.org/pdf/2005.11401)<br>[Tổng quan RAG của AWS](https://aws.amazon.com/what-is/retrieval-augmented-generation/) |
| 3 | Lab 26–27 — API Gateway và AWS SAM<br>- Đưa frontend mẫu lên môi trường triển khai và thử gọi API qua Postman.<br>- Xây dựng backend Lambda và API Gateway bằng AWS SAM. Kiểm tra tính năng thời gian chuyến đi và xử lý ảnh trong ứng dụng mẫu, sau đó dọn tài nguyên. | 01/12/2026 | 01/12/2026 | [Lab 26 — Frontend và API Gateway](https://000135.awsfcaj.com/en/1-front-end-deployment/)<br>[Lab 27 — AWS SAM](https://000066.awsfcaj.com/vi/1-introduce/) |
| 4 |  Immersion Day<br>- Xử lý đặc trưng bằng SageMaker Data Wrangler và xuất tập dữ liệu đã chuẩn bị.<br>- Thực hành huấn luyện, tinh chỉnh, đưa mô hình XGBoost vào triển khai và đánh giá kết quả. | 02/12/2026 | 02/12/2026 | []() |
| 5 | Kiểm thử và tinh chỉnh RAG<br>- Thử nghiệm với tập tài liệu đã thu thập, sau đó đối chiếu câu trả lời với các đoạn được truy xuất.<br>- Phân tích những trường hợp nội dung truy xuất chưa liên quan hoặc chưa cung cấp đủ thông tin. | 03/12/2026 | 03/12/2026 | [Tổng quan RAG của AWS](https://aws.amazon.com/what-is/retrieval-augmented-generation/)<br>[Bài nghiên cứu RAG](https://arxiv.org/pdf/2005.11401) |
| 6 | Lab 29 — AWS Toolkit và công cụ lập trình AI<br>- Nghiên cứu quy trình cài đặt và xác thực AWS Toolkit trong VS Code.<br>- Khám phá cách Amazon Q và nội dung CodeWhisperer trong lab hỗ trợ quá trình viết mã. | 04/12/2026 | 04/12/2026 | [Lab 29 — AWS Toolkit](https://000087.awsfcaj.com/vi/1-introduce/) |
| 7 | Ôn tập bổ sung — Kiểm thử RAG và SageMaker<br>- Xem lại các ca đánh giá, phân biệt những bước kiểm tra truy xuất, sinh câu trả lời và đánh giá mô hình. | 05/12/2026 | 05/12/2026 | [Tổng quan RAG của AWS](https://aws.amazon.com/what-is/retrieval-augmented-generation/)<br>[]() |

### KẾT QUẢ CẦN ĐẠT TRONG TUẦN 11

1. Giải thích cách mô hình ngôn ngữ dùng kết quả Hybrid Search để trả lời trong giao diện chat.
2. Triển khai và kiểm thử ứng dụng serverless mẫu bằng AWS SAM.
3. Chuẩn bị đặc trưng và đánh giá mô hình XGBoost triển khai trên SageMaker.
4. Xác định cách AWS Toolkit và công cụ lập trình AI hỗ trợ quy trình làm việc trong VS Code.
