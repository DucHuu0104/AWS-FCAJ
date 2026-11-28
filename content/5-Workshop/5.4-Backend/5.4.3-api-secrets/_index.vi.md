---
title: "API Gateway, IAM và Secrets"
weight: 3
chapter: false
pre: " <b> 5.4.3 </b> "
---

## 1. Định tuyến production

Mở `infra/cdk/lib/labelvoice-production-stack.js` và tìm biến `targets`. HTTP API dùng payload format 2.0 và stage `$default` tự triển khai route.

| Route | Lambda đích | Kết quả |
| --- | --- | --- |
| `GET /` | Site | Trang HTML |
| `GET /{proxy+}` | Site | CSS, JavaScript, model OCR và asset được handler cho phép |
| `GET /v1/health` | Site | Trạng thái handler, version, mode và cờ speech |
| `GET /v1/products/{gtin}` | Product | JSON sản phẩm hoặc trạng thái lỗi |
| `POST /v1/speech` | Speech | MP3 hoặc JSON lỗi |

Các route dùng truy cập công khai cho luồng đọc nhãn. API có throttle 10 request/giây, burst 20. Reserved concurrency lần lượt là Site 8, Product 2 và Speech 1, giúp tách lưu lượng tải OCR khỏi xử lý tra cứu.

Trong AWS Console sau khi production đã được triển khai, mở **API Gateway → LabelVoiceProduction → Routes**, đối chiếu từng integration. Trial dùng một handler chung và chỉ cung cấp các route đã định nghĩa trong trial stack.

> **Ảnh cần bổ sung LV-12**  
> Chụp Routes và Integrations với route product, health và speech của production. Nếu dùng trial, chụp route của `LabelVoiceTrial` và ghi đúng môi trường. Gợi ý tệp `5-4-api-routes.png`.

## 2. Quyền thực thi

| Role | Quyền phục vụ luồng |
| --- | --- |
| Site | Ghi log vào log group của Site |
| Product | Get/Put/Update/Delete item trong bảng cache, ghi log riêng |
| Speech | UpdateItem cho khóa quota speech, ghi log riêng, đọc đúng secret khi cấu hình có ARN |

Lambda resource permission cho phép API Gateway gọi hàm và giới hạn theo source account/API ARN. Trên Console, mở mỗi Lambda, xem **Configuration → Permissions** để đối chiếu execution role với source.

## 3. Secret cho Google TTS production

Đây là phần tùy chọn khi đã có dự án Google Cloud phù hợp. Trong Secrets Manager cùng region, tạo hoặc chọn secret do nhóm quản lý. Secret dùng **Plaintext** chứa raw API key, được giới hạn cho Google Cloud Text-to-Speech, với khóa mã hóa mặc định của Secrets Manager theo hướng dẫn repo.

Sao chép ARN của secret. Trong Git Bash dùng để triển khai production, nhập ARN.

```bash
read -r -p "Google TTS secret ARN: " LABELVOICE_GOOGLE_TTS_SECRET_ARN
export LABELVOICE_GOOGLE_TTS_SECRET_ARN
```

Sau đó synth, diff và deploy lại production theo bài 5.5.2. CDK tham chiếu secret có sẵn. Speech Lambda đọc `SecretString` bằng ARN và lấy khóa ở phía server.

Khi để biến ARN trống, cấu hình cloud speech bị tắt và UI dùng giọng thiết bị. Health trả cờ cấu hình speech, còn khả năng gọi thành công nhà cung cấp cần kiểm tra bằng một lượt nghe thực tế.

> **Ảnh cần bổ sung LV-13**  
> Chụp tên secret/ARN đã che phần tài khoản và quyền đọc secret trong role Speech. Giữ giá trị secret ngoài khung ảnh. Gợi ý tệp `5-4-speech-secret.png`.

## 4. Xem log và chẩn đoán

Production có bốn log group với retention 14 ngày. Trong CloudWatch, mở **Logs → Log groups** và tìm `LabelVoice`.

| Log group | Mục đích |
| --- | --- |
| `/aws/apigateway/LabelVoiceProduction` | requestId, routeKey, status, responseLength |
| `/aws/lambda/LabelVoiceSiteHandler` | Lỗi phục vụ tệp hoặc health |
| `/aws/lambda/LabelVoiceProductionHandler` | Lỗi lookup, bảng hoặc provider |
| `/aws/lambda/LabelVoiceSpeechHandler` | Lỗi speech hoặc secret |

Trong Git Bash có production profile và region.

```bash
MSYS_NO_PATHCONV=1 aws logs tail /aws/lambda/LabelVoiceProductionHandler \
  --since 10m --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
MSYS_NO_PATHCONV=1 aws logs tail /aws/apigateway/LabelVoiceProduction \
  --since 10m --profile "$AWS_PROFILE" --region "$LV_AWS_REGION"
```

Nếu có 403 khi đọc secret, kiểm tra ARN và execution role Speech. Nếu product trả 503, đối chiếu log với `DATA_TABLE`, cấu hình OFF và thời điểm request. Nếu 429, kiểm tra quota và `Retry-After`.

> **Ảnh cần bổ sung LV-14**  
> Chụp access log một request thành công và một lỗi có status rõ ràng. Gợi ý tệp `5-4-cloudwatch-logs.png`.

[Định nghĩa production API và role](https://github.com/nhanhqq/LabelVoice/blob/ac13457658214a346d6437fe648685a0287fbfbb/infra/cdk/lib/labelvoice-production-stack.js)
