---
title: "Cloud Mastery"
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

**Thời gian:** Thứ Bảy, ngày 14 tháng 11 năm 2026, 9AM - 12AM
**Địa điểm:** AWS Event Hall, tầng 26, Bitexco Tower, TP. Hồ Chí Minh

## **Mục tiêu sự kiện**

* Tìm hiểu AI/ML trên AWS, từ ML truyền thống và mô hình nền tảng đến quy trình xây dựng và vận hành tác nhân trên **Amazon Bedrock AgentCore**.
* Tìm hiểu cách xây dựng **trợ lý CNTT** với Strands Agents SDK, RAG và AgentCore Memory. [Strands Agents](https://aws.amazon.com/blogs/opensource/introducing-strands-agents-an-open-source-ai-agents-sdk/)
* Dùng **AgentCore Identity** để giới hạn ai được sử dụng tác nhân và tác nhân được truy cập tài nguyên nào. Áp dụng **Bedrock Guardrails** cho an toàn, quản trị và kiểm soát nội dung AI. [Xác thực trong AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-oauth.html)
* Truy vết lượt gọi mô hình và công cụ, đồng thời theo dõi độ trễ và lỗi với **AgentCore Observability** và **Amazon CloudWatch**. [Khả năng quan sát tác nhân](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
* Đo **chi phí trên mỗi tác vụ thành công** khi chọn mô hình và đặt giới hạn token, lượt gọi công cụ. Tăng **độ tin cậy** bằng giới hạn thời gian chờ, số lần thử lại và phương án dự phòng. [Tối ưu chi phí](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/cost-optimization.html) · [Xử lý lỗi công cụ](https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentops04-bp03.html)


## **Cấu trúc chương trình & Nội dung nổi bật**

### **Giới thiệu — From Prototype to Production**

Nguyên mẫu cho thấy tác nhân AI có thể dùng một mô hình và một nhóm công cụ để hoàn thành nhiệm vụ cụ thể. Khi đưa tác nhân vào vận hành, nhóm cần xác định ai được sử dụng, tác nhân được đọc dữ liệu nào và nên phản hồi ra sao khi dịch vụ phụ thuộc gặp lỗi. Cùng một bộ ca kiểm thử có thể giúp nhóm đối chiếu chất lượng, độ tin cậy và chi phí với mục tiêu ban đầu.

Workshop mở đầu bằng hoạt động giao lưu và phần tổng quan AI/ML trên AWS. Nội dung về Amazon SageMaker đề cập đến chuẩn bị dữ liệu, huấn luyện, triển khai và giám sát mô hình.

### **Live Demo — Trợ lý CNTT trên Amazon Bedrock AgentCore**

Phần trình diễn trực tiếp giới thiệu **trợ lý CNTT (IT Assistant)** sử dụng **Amazon Bedrock AgentCore**. Một tình huống điển hình là nhân viên cần tìm các bước đăng ký quyền truy cập VPN. Với tạo sinh tăng cường truy xuất (RAG), trợ lý có thể tìm hướng dẫn nội bộ liên quan, tóm tắt các bước và dẫn nguồn.

Có thể kiểm thử trợ lý với cả quy trình đã có hướng dẫn và yêu cầu chưa có trong tài liệu CNTT. Kiểm tra xem trợ lý có dẫn đúng hướng dẫn khi trả lời được và chỉ ra thông tin còn thiếu khi cần hỏi thêm hoặc hướng người dùng đến bộ phận hỗ trợ CNTT hay không.

### **Thiết kế luồng tác nhân với Strands Agents và AgentCore Memory**

Một phiên bản dùng **Strands Agents SDK** có thể khai báo chức năng tra cứu tài liệu CNTT dưới dạng công cụ chỉ đọc. Người phát triển xác định nhiệm vụ và phạm vi công cụ, còn mô hình quyết định khi nào cần gọi công cụ đó. Với câu hỏi tiếp nối như “Tôi nộp yêu cầu ở đâu?”, **AgentCore Memory** có thể giữ ngữ cảnh về yêu cầu truy cập VPN. Bước truy xuất cung cấp hướng dẫn làm căn cứ cho câu trả lời mới. [Tài liệu AWS về AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)

### **Kiểm soát quyền truy cập và nội dung khi vận hành**

Với trợ lý CNTT, **AgentCore Identity** giúp phân biệt ai được sử dụng trợ lý và trợ lý được truy cập tài nguyên nào khi xử lý yêu cầu. Giới hạn quyền ở các tài liệu và công cụ CNTT cần thiết. Dùng **Bedrock Guardrails** để áp dụng chính sách nội dung, rồi kiểm thử cả yêu cầu hợp lệ và yêu cầu vi phạm chính sách.

### **Theo dõi lỗi, độ tin cậy và chi phí**

Với **AgentCore Observability** trên **Amazon CloudWatch**, dấu vết của từng yêu cầu giúp xác định bước truy xuất, lượt gọi mô hình hay công cụ bên ngoài gây chậm hoặc lỗi. Khi công cụ không phản hồi, giới hạn thời gian chờ và số lần thử lại giúp yêu cầu dừng đúng lúc. Nếu lỗi kéo dài, tác nhân có thể giải thích phần thông tin đã xác minh được và phần chưa thể cung cấp.

Để so sánh hai cấu hình, dùng cùng bộ câu hỏi và ghi lại tỷ lệ câu trả lời đúng kèm nguồn, thời gian phản hồi và chi phí trên mỗi tác vụ hoàn thành đúng. Từ kết quả đó, nhóm có thể điều chỉnh lựa chọn mô hình, giới hạn token và số lượt gọi công cụ.

## **Những điều học được**

* Amazon SageMaker cung cấp **nền tảng ML toàn diện**, giúp giảm đáng kể độ phức tạp vận hành.  
* Việc chọn foundation model cần cân đối giữa **năng lực, chi phí và bài toán thực tế**.  
* **Prompt engineering là kỹ năng cốt lõi** ảnh hưởng trực tiếp đến chất lượng kết quả.  
* RAG là kiến trúc thiết yếu cho các ứng dụng AI cần truy cập **dữ liệu nội bộ hoặc thông tin thường xuyên thay đổi**.  
* An toàn và quản trị AI cần được **thiết kế ngay từ đầu**, không phải bổ sung sau.


## **Ứng dụng vào công việc**

* Xây dựng **ứng dụng GenAI theo mô hình RAG** với Amazon Bedrock cho hệ thống tài liệu nội bộ.  
* Xây dựng các **template prompt và best practices** dùng chung.  
* Tích hợp **Bedrock Guardrails** để đảm bảo an toàn và tuân thủ cho ứng dụng GenAI.


## **Trải nghiệm sự kiện**

Đây là một trong những workshop AI mang tính **thực hành cao nhất** mà tôi từng tham dự.  
Phần trình diễn **trợ lý CNTT trên Amazon Bedrock AgentCore** giúp tôi liên hệ các khái niệm GenAI với tình huống xử lý yêu cầu hỗ trợ CNTT của nhân viên.

* Điều hữu ích nhất là thấy cách trợ lý AI chia yêu cầu CNTT thành từng bước và dùng các công cụ được cấp để xử lý.  
* Việc hiểu rõ Guardrails giúp tôi tự tin hơn trong việc kiểm soát nội dung do AI sinh ra trong các ứng dụng thực tế.


## **Kết luận chính**

* **RAG là cầu nối giữa GenAI và dữ liệu doanh nghiệp**: giúp AI truy cập tri thức nội bộ mà không cần tái huấn luyện tốn kém.  
* **Prompt engineering vừa là nghệ thuật vừa là kỹ năng kỹ thuật**: cần luyện tập thường xuyên để đạt hiệu quả cao.  
* **An toàn & bảo mật AI là yếu tố bắt buộc**: Guardrails nên là thành phần đầu tiên trong quá trình xây dựng ứng dụng GenAI, không phải phần bổ sung sau cùng.

### **Một số hình ảnh tại sự kiện**

![Slide trình bày về phân quyền trong Bedrock AgentCore Gateway](/images/4-Event/Event-3/3.1.jpg)

![Ảnh selfie nhóm trong hội trường Community Day](/images/4-Event/Event-3/3.2.jpg)

![Người tham dự theo dõi phần trình bày tại Community Day](/images/4-Event/Event-3/3.3.jpg)

![Ảnh tập thể Community Day tại địa điểm AWS](/images/4-Event/Event-3/3.4.jpg)
