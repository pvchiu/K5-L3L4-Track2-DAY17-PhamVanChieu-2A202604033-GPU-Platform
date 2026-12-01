# Phân loại ảnh kiện hàng theo lô

## 1. Ứng dụng và tải

Các kho gửi ảnh kiện hàng theo lô và lấy nhãn theo mã ảnh. Kịch bản tải đỉnh giả định có 30 kho gửi 100 ảnh mỗi kho trong một giây, tương đương 3.000 ảnh/s. Tải trung bình giả định là 300 ảnh/s. Mục tiêu là p95 dưới 2 giây tính từ lúc nhận ảnh đến khi có nhãn.

## 2. Nút thắt và bằng chứng

Tầng nhận ảnh chủ yếu chờ ghi ảnh và đẩy công việc vào hàng đợi. Tầng phân loại dùng GPU. S1 đo throughput 2.237,48 ảnh/s trên T4 với batch 32. Trong mô phỏng S2, policy theo hàng đợi giảm p95 chờ từ 175 xuống 2 giây. Kết quả đó là bằng chứng để chọn tín hiệu scale, còn SLO đầu cuối cần load test riêng.

[Nguồn S1](../../results/s1.json) · [Nguồn S2](../../results/s2.json)

## 3. Sizing

| Tầng | Năng lực một replica | Replica đỉnh ở mức sử dụng 70% | L = λW |
|---|---:|---|---|
| Nhận ảnh | 1.000 ảnh/s, giả định | ⌈3.000 / (1.000 × 0,7)⌉ = 5 | 3.000 × 0,05 = 150 ảnh |
| Phân loại | 2.237,48 ảnh/s, lấy từ S1 | ⌈3.000 / (2.237,48 × 0,7)⌉ = 2 | 3.000 × 0,5 = 1.500 ảnh |

Các giá trị W trong bảng là thời gian trung bình giả định. Với cold start triển khai 5 giây, tải đỉnh duy trì có thể đưa đến 3.000 × 5 = 15.000 ảnh trong lúc chờ replica mới. Nếu chỉ có một đợt kéo dài đúng một giây, đợt đó đưa đến 3.000 ảnh. Hai replica GPU có năng lực mục tiêu khoảng 3.132 ảnh/s trước overhead dịch vụ, nên cần kiểm chứng biên dự phòng khi load test.

[Cấu hình sizing](design.yaml)

## 4. Kiến trúc và scale

`Kho → Deployment nhận ảnh → hàng đợi → Deployment GPU → kho kết quả`

Tầng nhận ảnh scale theo số yêu cầu đồng thời. Tầng GPU dùng độ sâu hàng đợi để quyết định số worker và theo dõi tuổi ảnh cũ nhất để phát hiện nguy cơ trễ. Trước đợt gửi dự kiến, làm nóng đủ hai worker GPU vì cold start triển khai giả định 5 giây dài hơn SLO 2 giây. Khi tuổi ảnh cũ nhất vượt ngân sách chờ, giới hạn tốc độ nhận theo từng kho.

## 5. GPU và quota

Dùng một Tesla T4 riêng cho mỗi worker GPU vì đây là cấu hình đã có số đo S1. Giữ một GPU ở tải thấp và hai ở đỉnh. Nếu chia cụm với nhóm khác, cấp quota GPU theo namespace cho dịch vụ và áp hạn mức nhận ảnh theo kho.

## 6. Manifest

Deployment nhận ảnh có Service nội bộ. Deployment phân loại yêu cầu một GPU trên mỗi pod và dùng startup probe cùng readiness probe. Image ứng dụng cần triển khai endpoint /ready chỉ trả thành công sau khi model đã nạp và warmup. Hai manifest mô tả các workload và cần image, hàng đợi cùng cấu hình kết nối khi triển khai.

[Nhận ảnh](manifests/ingest.yaml) · [Worker GPU](manifests/classifier.yaml)

## 7. Sự cố

| Tình huống | Phát hiện | Phản ứng |
|---|---|---|
| Nhiều kho đẩy ảnh cùng lúc | Độ sâu hàng đợi, tuổi ảnh cũ nhất, p95 trả nhãn | Làm nóng worker và giới hạn tốc độ theo kho |
| Ảnh hỏng bị retry nhiều lần | Lỗi giải mã và số lần retry theo mã ảnh | Đưa ảnh lỗi định dạng vào hàng đợi lỗi và trả trạng thái |
| Worker dừng sau suy luận, trước khi xác nhận | Tin nhắn phát lại hoặc khóa xử lý trùng | Lưu nhãn theo mã kho, mã ảnh và phiên bản model, rồi mới xác nhận |

## 8. Chi phí

Một và hai GPU chạy cả ngày tương ứng 24 và 48 GPU-giờ. Với giá giả định 0,50 USD/GPU-giờ và lịch 14 giờ dùng một GPU, 10 giờ dùng hai GPU, chi phí GPU là 17 USD/ngày. Ở 300 ảnh/s trung bình, 25,92 triệu ảnh/ngày cho chi phí khoảng 0,000656 USD mỗi 1.000 ảnh, chưa tính CPU, lưu trữ và hàng đợi. Giãn lịch gửi giữa các kho có thể giảm thời gian cần hai GPU, đổi lại các kho phải tuân theo lịch gửi và có thể chờ trước lúc tải ảnh lên.
