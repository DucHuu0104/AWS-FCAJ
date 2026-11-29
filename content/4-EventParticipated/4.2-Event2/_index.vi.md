---
title: "Buildrathon Kickoff: Code the Future with CMC Global"
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---
**Địa điểm**: AWS Event Hall, L26 Bitexco Tower, HCMC  
**Thời gian**: 9AM - 12AM Thứ Bảy, ngày 26 tháng 09 năm 2026

## **Mục Đích Của Sự Kiện**

- **Khám phá AI tạo sinh và tác nhân AI:** Mở rộng hiểu biết về AWS Cloud, các xu hướng Agentic AI mới nổi và cách các doanh nghiệp hàng đầu ứng dụng AI để giải quyết những thách thức thực tế trong kinh doanh.
- **Thực hành:** Nâng cao kỹ năng kỹ thuật thông qua việc thiết kế và phát triển các giải pháp tác nhân AI dưới sự hướng dẫn của các chuyên gia trong ngành.
- **Kết nối chuyên môn:** Mở rộng mạng lưới quan hệ, trao đổi góc nhìn và tìm kiếm cơ hội hợp tác với những người cùng đam mê công nghệ Cloud và AI.

## **Danh Sách Diễn Giả**

* **Thien Lu** – Program manager FCAJ
* **Truong Bui** – Tech Lead CMC Global
* **Phong Pham** – Program manager FCAJ

## **Nội Dung Nổi Bật**

### **Tư duy thiết kế trong talkshow The Thinking Behind Building The Bot**

* Phần trao đổi cùng CMC Global gắn kiến trúc AI Agent với cách doanh nghiệp giao việc cho hệ thống.
* Chẳng hạn, khi thiết kế trợ lý hỗ trợ nội bộ, nhóm phải xác định trợ lý được đọc tài liệu nào và được phép thay người dùng thực hiện thao tác gì.
* Để tra cứu một chính sách, trợ lý cần tìm đúng đoạn văn bản.
* Để gửi một yêu cầu, trợ lý còn cần có đủ thông tin, có quyền thực hiện và cho người dùng kiểm tra nội dung trước khi gửi.
* Hai yêu cầu trông gần giống nhau trên giao diện chat nhưng dẫn đến hai cách thiết kế khác nhau.

### **Thực hành với thử thách AI Agent**

* Bài tập có mentor hướng dẫn kết hợp việc viết prompt, sử dụng kho tri thức và kỹ thuật tạo sinh có hỗ trợ truy xuất (RAG) trên AWS.
* Mỗi thành phần đảm nhiệm một bước trong quá trình tạo câu trả lời.
* Kho tri thức cung cấp tài liệu tham khảo, bước truy xuất chọn đoạn liên quan đến câu hỏi, còn prompt hướng dẫn mô hình sử dụng đoạn đó để trả lời.
* Qua các bài thử thách, em thấy việc tách ba khâu giúp nhóm xác định từng điểm cần kiểm tra khi câu trả lời sai, trước khi sửa nguyên mẫu.

#### **Phân biệt lỗi truy xuất tài liệu với lỗi trong prompt**

* Nếu trợ lý trả lời sai về thời lượng mùa thi, bước đầu tiên của em là xem nó đã nhận được đoạn tài liệu nào.
* Thông báo về buổi khai mạc mô tả một sự kiện.
* Thông báo về mùa thi mô tả cả chương trình.
* Nếu hệ thống lấy nhầm tài liệu, em sẽ kiểm tra cách đặt nhãn và cách chọn đoạn văn.
* Nếu mô hình đã nhận đúng đoạn mà vẫn nhầm hai khái niệm, em sẽ sửa hướng dẫn trong prompt để làm rõ phạm vi câu hỏi.
* Cách kiểm tra này giúp em biết thay đổi nào thực sự cải thiện kết quả.

#### **Kiểm thử cả những câu hỏi khó trả lời**

* Em sẽ giữ lại ba tình huống để nhóm có thể chạy lại sau mỗi lần chỉnh sửa:
  * **Câu hỏi có đáp án trong tài liệu.** Hỏi mùa thi kéo dài bao lâu, sau đó đối chiếu cả câu trả lời lẫn đoạn tài liệu được dẫn.
  * **Câu hỏi mơ hồ.** Hỏi “Sự kiện kéo dài bao lâu?” và xem trợ lý có hỏi lại người dùng đang nói đến buổi khai mạc hay toàn bộ mùa thi hay không.
  * **Câu hỏi thiếu dữ liệu.** Hỏi số thành viên tối đa của một đội trong khi thông báo đang dùng không nêu giới hạn. Trợ lý cần chỉ rõ thông tin còn thiếu và hướng người tham gia đến ban tổ chức.
* Ba trường hợp này kiểm tra ba khả năng khác nhau: trả lời đúng, làm rõ ý định và nhận biết giới hạn của tài liệu.
* Dùng lại cùng bộ câu hỏi giúp nhóm so sánh kết quả trước và sau khi áp dụng góp ý của mentor.

### **Cách xây dựng một AI Agent**

#### **Xác định nhiệm vụ và phạm vi hoạt động**

* **Bắt đầu từ kết quả cụ thể.** Một AI Agent hỗ trợ CNTT nội bộ có thể trả lời câu hỏi về chính sách và giúp nhân viên tạo phiếu hỗ trợ. Với câu hỏi chính sách, kết quả cần có câu trả lời kèm nguồn. Với yêu cầu tạo phiếu, agent cần hiển thị nội dung để nhân viên xác nhận, rồi trả về mã phiếu sau khi gửi.
* **Quy định agent được đọc và thao tác những gì.** Cho agent truy cập tài liệu hỗ trợ đã được phê duyệt và cấp các công cụ cần cho nhiệm vụ. Ứng dụng kiểm tra quyền của nhân viên và các trường bắt buộc trước khi gửi phiếu. Nếu còn thiếu thông tin, agent hỏi lại. Các yêu cầu cần quyền quản trị được chuyển cho đội CNTT.
* **Đặt điều kiện dừng và chuyển tiếp.** Khi tài liệu không đủ để trả lời hoặc hệ thống tạo phiếu báo lỗi nhiều lần, agent dừng và thông báo những gì đã xác minh hoặc đã thực hiện. Nhân viên có thể tiếp tục xử lý từ đó.

#### **Kết hợp các thành phần chính**

* **Mô hình và hướng dẫn.** Mô hình đọc yêu cầu và chọn bước tiếp theo. Phần hướng dẫn quy định khi nào cần tra cứu, hỏi thêm, đề xuất tạo phiếu hoặc trả lời trực tiếp.
* **Kho tri thức và công cụ.** Kho tri thức cung cấp các đoạn chính sách liên quan. Mỗi công cụ có nhiệm vụ và đầu vào rõ ràng. Chẳng hạn, công cụ tạo phiếu cần danh mục, tiêu đề và mô tả, sau đó trả về mã phiếu hoặc thông tin lỗi.
* **Luồng thực thi và trạng thái tác vụ.** Ứng dụng kiểm tra từng đề xuất gọi công cụ, thực hiện khi đủ điều kiện rồi chuyển kết quả về cho mô hình. Ứng dụng ghi nhận phiếu đã được xác nhận hay đã gửi để tránh tạo trùng khi người dùng hỏi tiếp hoặc hệ thống thử lại.

#### **Kiểm soát và đo chi phí**

* **Phân luồng theo độ phức tạp.** Với câu hỏi chính sách đơn giản, có thể tra cứu tài liệu rồi gọi mô hình một lần. Dùng mô hình chi phí thấp hơn cho các yêu cầu mà nó xử lý ổn định qua kiểm thử. Dành mô hình có khả năng cao hơn cho yêu cầu cần đối chiếu nhiều chính sách hoặc làm rõ nội dung mơ hồ.
* **Giảm xử lý lặp lại.** Chỉ gửi các đoạn tài liệu liên quan và phần hội thoại cần thiết vào mô hình. Tái sử dụng kết quả tra cứu ít thay đổi giữa những người dùng có cùng quyền truy cập và làm mới kết quả khi nguồn thay đổi. Đặt giới hạn token, số lần gọi công cụ, số lần thử lại và thời gian xử lý cho mỗi yêu cầu.
* **Đo chi phí trên mỗi yêu cầu xử lý đúng.** Lấy tổng chi phí gọi mô hình, truy xuất tài liệu và chạy công cụ chia cho số yêu cầu hoàn thành đúng. Đối chiếu chỉ số này với tỷ lệ hoàn thành và thời gian phản hồi trên cùng một bộ yêu cầu trước khi chọn cấu hình rẻ hơn.

### **Liên hệ bài thực hành với định hướng nghề nghiệp**

* Phần hỏi đáp đề cập đến nghề nghiệp trong lĩnh vực Cloud, chứng chỉ và thử thách Buildrathon.
* Người tham dự cũng có cơ hội trao đổi trực tiếp với đội ngũ tuyển dụng của CMC Global và tìm đồng đội.
* Với em, phần trao đổi cho thấy bài thực hành kỹ thuật còn có giá trị khi chia sẻ kinh nghiệm làm việc.
* Một nguyên mẫu nhỏ giúp em trình bày cụ thể phần mình đóng góp, lựa chọn kỹ thuật đã thực hiện và căn cứ khiến em thay đổi lựa chọn đó.

## **Những Gì Học Được**

* Xác định AI Agent được đọc tài liệu nào và thực hiện thao tác gì, cùng thông tin, quyền và bước kiểm tra cần thiết trước khi thao tác.
* Kiểm tra riêng đoạn tài liệu được truy xuất và prompt khi tìm nguyên nhân khiến câu trả lời dựa trên kho tri thức bị sai.
* Dùng lại các câu hỏi có đáp án, câu hỏi mơ hồ và câu hỏi thiếu dữ liệu để đánh giá tác động của mỗi lần chỉnh sửa.
* Dùng câu hỏi ban đầu, đoạn truy xuất và câu trả lời để giải thích và kiểm chứng quyết định kỹ thuật khi trao đổi với mentor, đồng đội hoặc nhà tuyển dụng.
* Xác định nhiệm vụ của AI Agent rồi chọn mô hình, kho tri thức và công cụ phù hợp. Đo chi phí trên mỗi yêu cầu xử lý đúng cùng với chất lượng và thời gian phản hồi.

## **Ứng Dụng Vào Công Việc**

* Áp dụng AI-DLC vào quy trình hiện tại để giảm thời gian lập kế hoạch, thiết kế và rà soát.

* Sử dụng Amazon Q Developer để đẩy nhanh việc viết mã, thiết kế kiến trúc và kiểm thử.

* Dùng KIRO cho các dự án cần tạo nguyên mẫu nhanh hoặc trình bày trực quan.

* Xác định quy trình rõ ràng và ghi lại lý do của từng quyết định để kiểm soát chất lượng khi AI tham gia sâu vào vòng đời phát triển phần mềm.

* Thử xây dựng AI Agent hỗ trợ CNTT nội bộ có thể trả lời từ tài liệu đã phê duyệt và hỏi xác nhận trước khi gửi phiếu. So sánh các cấu hình mô hình trên cùng bộ ca kiểm thử trước khi mở rộng nguyên mẫu.

## **Trải Nghiệm Trong Sự Kiện**

Buổi học đem lại góc nhìn rõ ràng về cách GenAI đang thay đổi software engineering.  
Các diễn giả cung cấp phương pháp thực tế, công cụ hiện đại, và hướng triển khai phù hợp cho mọi quy mô dự án.  
Việc kết hợp Amazon Q Developer và KIRO tạo nên bức tranh trọn vẹn về AI-driven development – từ enterprise workflows đến prototype builds.

Bài thực hành tại Buildrathon giúp em thấy một mục tiêu cụ thể định hình toàn bộ AI Agent như thế nào. Với yêu cầu hỗ trợ CNTT, em có thể phác thảo luồng từ bước tìm đúng chính sách đến bước chuẩn bị phiếu để nhân viên kiểm tra. Qua ví dụ này, em biết cần cân nhắc agent cần thông tin gì, khi nào người phụ trách nên tiếp nhận và cách theo dõi chi phí để xử lý đúng một yêu cầu.

### **Một số hình ảnh khi tham gia sự kiện**

![Ảnh selfie nhóm trước poster sự kiện](/images/4-Event/Event-2/1.1.jpg)

![Ảnh selfie nhóm tại Buildrathon Kickoff](/images/4-Event/Event-2/1.2.jpg)

![Ảnh selfie trong hội trường sự kiện](/images/4-Event/Event-2/1.3.jpg)

![Ảnh tập thể người tham dự Buildrathon Kickoff](/images/4-Event/Event-2/1.4.jpg)

![Người tham dự ngồi trong hội trường Buildrathon Kickoff](/images/4-Event/Event-2/1.5.jpg)
