---
title: "Bản đề xuất"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LabelVoice – Công cụ đọc nhãn thực phẩm bằng tiếng Việt

## Ứng dụng web hỗ trợ đọc nhãn với kiến trúc AWS serverless

### 1. Tóm tắt

Chữ in nhỏ trên bao bì khiến người lớn tuổi và những người gặp khó khăn khi đọc khó tiếp cận thông tin về thành phần và dinh dưỡng. LabelVoice là ứng dụng web có thể cài đặt (PWA), ưu tiên thiết bị di động, giúp người dùng xem thông tin bằng chữ lớn và nghe nội dung đọc thành tiếng bằng tiếng Việt.

Người dùng có thể quét hoặc nhập mã vạch để tra cứu thông tin từ Open Food Facts, hoặc chụp ảnh nhãn để nhận dạng chữ ngay trên thiết bị. Khi dữ liệu tra cứu thiếu hoặc không tìm thấy sản phẩm, người dùng vẫn có thể đọc thông tin trực tiếp từ bao bì, xem lại nội dung nhận dạng và chỉnh sửa trước khi sử dụng. Ứng dụng hiển thị nguồn và trạng thái xác minh theo từng mục thông tin, bao gồm dữ liệu còn thiếu, khác nhau giữa các nguồn hoặc được nhận dạng từ ảnh và chưa xác minh. Việc kết hợp hai cách đọc giúp giảm phụ thuộc vào độ bao phủ của cơ sở dữ liệu sản phẩm.

Trên AWS, Amazon API Gateway và AWS Lambda phục vụ ứng dụng, tra cứu sản phẩm và xử lý yêu cầu tạo giọng nói trên đám mây khi dịch vụ được cấu hình. Amazon DynamoDB lưu bộ nhớ đệm và theo dõi hạn mức. AWS IAM quản lý quyền thực thi, Amazon CloudWatch thu thập nhật ký, còn AWS CDK và CloudFormation định nghĩa và triển khai hạ tầng. Kiến trúc serverless cho phép hệ thống điều chỉnh theo lưu lượng và dùng bộ nhớ đệm để giảm số lần gọi dịch vụ bên ngoài.

---

### 2. Vấn đề và giải pháp

#### Vấn đề

Thành phần, thông tin dinh dưỡng và cảnh báo in trên nhãn thực phẩm thường nằm trong vùng chữ nhỏ hoặc khó đọc do bao bì cong và phản sáng. Việc tra cứu qua mã vạch có thể nhanh hơn, nhưng dữ liệu trực tuyến có thể thiếu một số mục hoặc khác với bao bì đang cầm trên tay. Người dùng cần biết thông tin đến từ đâu và mục nào cần đối chiếu lại trên nhãn.

#### Giải pháp

1. **Tra cứu theo mã vạch.** Người dùng quét bằng camera hoặc nhập mã thủ công. Khi tích hợp Open Food Facts được bật, hệ thống trả về các mục có dữ liệu, chẳng hạn như thành phần, dinh dưỡng và thông tin chất gây dị ứng ghi trên nhãn.
2. **Đọc chữ trên bao bì.** Khi tra cứu thiếu dữ liệu, người dùng có thể chụp hoặc chọn ảnh, khoanh vùng chữ, rồi xem lại và chỉnh sửa kết quả OCR tiếng Việt. Ảnh được xử lý trên thiết bị. Văn bản nhận dạng được hiển thị là chưa xác minh và được giữ riêng với dữ liệu nguồn.
3. **Xem nguồn và nghe từng mục.** Giao diện ưu tiên chữ lớn và tốc độ đọc chậm. Thông tin chưa có dữ liệu hoặc có khác biệt giữa các nguồn được trình bày rõ. Người dùng có thể nghe từng mục và điều chỉnh tốc độ đọc.

Ứng dụng cũng hỗ trợ so sánh hai sản phẩm và hiển thị nguồn theo từng mục. Người dùng có thể bật lịch sử mã vạch trên thiết bị hoặc xuất bản tóm tắt thông tin đang hiển thị dưới dạng văn bản.

#### Lợi ích và cách đánh giá

- **Khả năng tiếp cận.** Chữ lớn và giọng đọc tiếng Việt hướng đến việc giúp người dùng tự tìm và đọc các mục quan trọng trên nhãn. Đánh giá bằng tỷ lệ hoàn thành tác vụ, thời gian thực hiện và mức hỗ trợ cần thiết trong buổi thử nghiệm.
- **Khả năng tra cứu khi nguồn trực tuyến thiếu dữ liệu.** Đánh giá tỷ lệ tìm thấy sản phẩm theo mã vạch và tỷ lệ người dùng đọc được mục cần tìm bằng ảnh nhãn khi tra cứu thiếu kết quả.
- **Mức độ rõ ràng của thông tin.** Kiểm tra người dùng có nhận ra nguồn dữ liệu, mục chưa xác minh và trường hợp các nguồn ghi khác nhau hay không. Đo độ trễ tra cứu và thời gian OCR riêng trên thiết bị thử nghiệm.

* **Hiệu quả chi phí**

  * Chi phí hạ tầng AWS ước tính: **$27.91/tháng** → **$334.92/12 tháng**.
  * Nỗ lực triển khai: tổng **592 giờ**, ≈ **$637.12** cho chi phí nhân sự (Solution Architect + Software Engineer + AI Engineer).

---

### 3. Kiến trúc giải pháp

LabelVoice chia luồng xử lý giữa trình duyệt và các dịch vụ serverless. Sơ đồ trình bày luồng tra cứu sản phẩm, nhận dạng chữ trên thiết bị và đọc bằng giọng nói, cùng hạ tầng production và môi trường thử nghiệm độc lập.

![Sơ đồ kiến trúc LabelVoice](/images/2-Proposal/labelvoice-architecture.jpg)

- **Trình duyệt.** Ứng dụng giải mã mã vạch bằng BarcodeDetector hoặc ZXing và nhận dạng chữ tiếng Việt bằng Tesseract.js. Sau lần tải đầu, service worker có thể dùng lại giao diện và tài nguyên OCR đã lưu đệm khi mất mạng. Tra cứu sản phẩm cần kết nối mạng.
- **API và dữ liệu.** Amazon API Gateway định tuyến tới ba hàm AWS Lambda riêng để phục vụ tệp web và kiểm tra trạng thái, tra cứu sản phẩm và xử lý giọng nói. Hàm tra cứu kiểm tra bộ nhớ đệm DynamoDB theo mã sản phẩm (GTIN) rồi gọi Open Food Facts khi cần. Bảng DynamoDB cũng lưu bộ đếm hạn mức và dùng thời hạn lưu (TTL) cho các bản ghi tạm.
- **Giọng đọc.** Khi chưa bật giọng đọc trên đám mây, trình duyệt dùng giọng tiếng Việt có sẵn trên thiết bị. Nếu dịch vụ đám mây đã được cấu hình, khi người dùng yêu cầu nghe kết quả tra cứu, ứng dụng có thể gửi đoạn văn bản cần đọc qua `POST /v1/speech`. Hàm Lambda kiểm tra hạn mức và gọi Google Cloud Text-to-Speech. Khóa API được đọc từ AWS Secrets Manager.
- **Phân quyền và giám sát.** AWS IAM cấp quyền theo vai trò thực thi của từng hàm. Amazon CloudWatch thu thập nhật ký truy cập API và nhật ký Lambda để theo dõi lỗi và tình trạng giới hạn yêu cầu.
- **Triển khai.** AWS CDK định nghĩa các stack CloudFormation riêng cho production và thử nghiệm. Stack thử nghiệm dùng dữ liệu giả lập và Amazon S3 để lưu gói mã Lambda tạm thời. Thiết kế production được định nghĩa trong mã nguồn. Việc vận hành thực tế cần được xác nhận trên môi trường đích.

---

### 4. Triển khai kỹ thuật

#### Các hạng mục triển khai

- **Luồng đọc nhãn trên thiết bị.** Xây dựng PWA với hai thao tác chính là quét mã vạch và đọc chữ từ ảnh. Duy trì lựa chọn nhập mã thủ công khi người dùng từ chối quyền camera hoặc trình duyệt gặp lỗi quét.
- **Tra cứu và hiển thị dữ liệu.** Kiểm tra mã GTIN, tích hợp Open Food Facts, lưu bộ nhớ đệm và hiển thị nguồn cũng như trạng thái theo từng mục. Giữ riêng thông tin được ghi nhận và cảnh báo “có thể chứa” khi nguồn cung cấp cả hai.
- **OCR và giọng đọc.** Cho phép chọn vùng chữ, xem lại văn bản nhận dạng, nghe từng mục và điều chỉnh tốc độ. Kiểm tra phương án dùng giọng thiết bị khi giọng đọc đám mây chưa được cấu hình hoặc không phản hồi.
- **Hạ tầng và kiểm thử.** Kiểm tra cấu hình CDK, định tuyến API, quyền IAM và các hạn mức. Chạy thử với dữ liệu giả lập, sau đó xác thực camera, OCR, giọng tiếng Việt và thao tác cài PWA trên điện thoại thật.

#### Yêu cầu kỹ thuật

- Dùng HTTPS cho môi trường thử trên điện thoại. Kiểm tra quyền camera, khả năng cài PWA và giọng tiếng Việt trên từng trình duyệt mục tiêu.
- Trước khi bật Open Food Facts cho môi trường production, xác nhận cấu hình nguồn, email liên hệ của dự án, yêu cầu ghi nguồn và điều kiện sử dụng dữ liệu.
- Khi bật Google Cloud Text-to-Speech, cấu hình khóa ở phía máy chủ và thông báo rõ khi thao tác nghe sẽ gửi văn bản đến nhà cung cấp.

---

### 5. Tiến độ và mốc bàn giao dự kiến

Khung đề xuất giữ **12 tuần**, chia thành sáu giai đoạn. Các mốc dưới đây là kế hoạch triển khai và xác thực.

| Thời gian | Mốc bàn giao |
| --- | --- |
| Tuần 1–2 | Chốt đối tượng sử dụng, luồng đọc nhãn và tiêu chí đánh giá khả năng tiếp cận. |
| Tuần 3–4 | Dựng PWA và hoàn thành luồng tra cứu bằng mã nhập tay hoặc camera. |
| Tuần 5–6 | Tích hợp Open Food Facts và hiển thị nguồn, trạng thái dữ liệu theo từng mục. |
| Tuần 7–8 | Hoàn thành luồng ảnh nhãn, xem lại OCR, giọng đọc và phương án xử lý khi tra cứu thiếu dữ liệu. |
| Tuần 9–10 | Kiểm tra triển khai stack AWS thử nghiệm với dữ liệu giả lập, gồm định tuyến, bộ nhớ đệm, hạn mức và nhật ký. |
| Tuần 11–12 | Xác thực trên điện thoại và với người dùng mục tiêu, rà soát điều kiện vận hành production và bàn giao hướng dẫn. |

---

### 6. Ước tính ngân sách

#### Chi phí hạ tầng (theo tháng) 

### Infrastructure Costs

| Service             | Monthly Cost (USD) | 12-Month Cost (USD) |
|---------------------|--------------------|----------------------|
| Amazon S3           | $1.80              | $21.60              |
| Amazon API Gateway  | $0.05              | $0.60               |
| Amazon DynamoDB     | $4.02              | $48.24              |
| AWS Secrets Manager | $1.08              | $12.96              |
| Amazon Route 53     | $2.04              | $24.48              |
| Amazon Cognito      | $1.00              | $12.00              |
| AWS Amplify         | $16.25             | $195.00             |
| Amazon CloudWatch   | $0.53              | $6.36               |
| Amazon Bedrock      | $1.13              | $13.56              |
| Amazon Lambda       | $0.01              | $0.12               |
| **Total**           | **$27.91/month**   | **$334.92/12 months** |

[AWS Pricing Calculator](https://calculator.aws/#/estimate?id=6af211cf355aa8c5fdea086c5c93f422e7345f19)

### Implementation Team Cost

| Role               | Hourly Rate (USD) |
|--------------------|-------------------|
| Solution Architect | $2.30/hour        |
| Software Engineer  | $0.70/hour        |
| AI Engineer        | $0.70/hour        |

**Total estimated project effort:** 592 hours → ≈ **$637.12 USD**.

---

### 7. Đánh giá rủi ro

| Rủi ro | Biện pháp giảm thiểu |
| --- | --- |
| Ảnh mờ, phản sáng hoặc nhãn cong làm OCR đọc sai. | Cho phép chọn lại vùng chữ, chụp lại hoặc chỉnh văn bản. Giữ trạng thái chưa xác minh cho nội dung OCR. |
| Open Food Facts thiếu dữ liệu hoặc có khác biệt với bao bì. | Hiển thị nguồn và trạng thái theo từng mục. Đánh dấu dữ liệu chưa rõ hoặc mâu thuẫn, đồng thời cho phép đọc trực tiếp từ ảnh nhãn để người dùng đối chiếu. |
| Trình duyệt không cấp quyền camera hoặc thiếu giọng tiếng Việt. | Duy trì nhập mã thủ công và hiển thị chữ lớn. Kiểm tra camera và giọng đọc trên thiết bị thật, đồng thời cho người dùng lựa chọn giọng đám mây khi dịch vụ đã được cấu hình. |
| Dịch vụ bên ngoài chậm, gián đoạn hoặc vượt hạn mức. | Dùng bộ nhớ đệm, giới hạn yêu cầu và theo dõi lỗi qua CloudWatch. Khi tra cứu không khả dụng, hướng người dùng tới luồng đọc ảnh nhãn. |
| Văn bản được gửi ra ngoài khi dùng giọng đám mây. | Xử lý ảnh trên thiết bị. Thông báo ngay tại nút nghe và chỉ gửi phần văn bản cần đọc. Giữ khóa API ở phía máy chủ. |

---

### 8. Kết quả kỳ vọng

- **Đối với người dùng.** Người lớn tuổi và người gặp khó khăn khi đọc chữ nhỏ có thể tự tra cứu, xem bằng chữ lớn hoặc nghe các mục trên nhãn. Họ có thể nhận biết nguồn và biết khi nào cần đối chiếu lại với bao bì.
- **Đối với hệ thống.** PWA hỗ trợ cả mã vạch và OCR tiếng Việt, với luồng thay thế khi nguồn trực tuyến thiếu dữ liệu. Hạ tầng AWS được định nghĩa bằng CDK, có cấu hình production và thử nghiệm riêng cùng cơ chế phân quyền, hạn mức và nhật ký để phục vụ vận hành.
- **Đối với bước xác thực.** Hoàn tất kiểm thử trên điện thoại thật và thử nghiệm với người dùng mục tiêu. Ghi nhận khả năng hoàn thành tác vụ, chất lượng nhận dạng và độ dễ nghe trước khi đánh giá mức độ sẵn sàng đưa vào sử dụng.

#### Tài liệu kỹ thuật

- [Mã nguồn và hướng dẫn triển khai LabelVoice](https://github.com/nhanhqq/LabelVoice)
- [Phạm vi chức năng của PWA](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/WEB_SCOPE.md)
- [Danh mục dịch vụ AWS và vai trò trong kiến trúc](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/diagrams/AWS_SERVICE_INVENTORY.md)
- [Kế hoạch xác thực trên điện thoại và nhãn sản phẩm](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/docs/PHONE_AND_PRODUCT_VALIDATION_PLAN.md)
