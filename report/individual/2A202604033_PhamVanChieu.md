# Báo cáo cá nhân · Lab 17

## 1. Thông tin học viên

| Mục | Thông tin |
|---|---|
| Họ và tên | Phạm Văn Chiều |
| MSSV | 2A202604033 |
| Lớp | L3-Track2-H202 |
| Email | chieuchieupham1011@gmail.com |
| Ngày học Day17 | 01/12/2026 |
| Môi trường S1 | Google Colab, Tesla T4, PyTorch 2.14.1+cu130 |
| Môi trường S2 | Laptop Windows 11, Python 3.14.6, 8 worker trong matrix |

[Repo bài nộp](https://github.com/pvchiu/K5-L3L4-Track2-DAY17-PhamVanChieu-2A202604033-GPU-Platform) · [Môi trường GPU](../../results/env.json) · [Môi trường laptop](../../results/local.json)

## 2. Tóm tắt cách làm

Tôi đo baseline và profile trên GPU thật, thay đổi từng yếu tố và export lượt ưu tiên throughput. Trên laptop, tôi lưu dự đoán trước khi chạy matrix, sau đó kiểm tra scaling, chia dữ liệu và mô phỏng autoscale. Tôi dùng các kết quả này để thiết kế dịch vụ phân loại ảnh kiện hàng theo lô.

## 3. Kết quả và bằng chứng

| Phần | Kết quả và đường dẫn |
|---|---|
| S1 | Baseline và ba lượt thử, chọn train-batch32-workers2-infer32. [Stack](../../submission/s1/STACK.md) · [Phân tích và các benchmark](../../submission/s1/OPTIMISE.md) · [Profile](../../results/s1/profile_baseline_summary.json) · [Export](../../results/s1.json) |
| S2 | Dự đoán lưu ở commit 01be9a5 trước matrix. [Dự đoán](../../submission/s2/predictions.yaml) · [Matrix](../../results/s2/matrix.json) · [Phân tích và các phép đo](../../submission/s2/FINDINGS.md) · [Export](../../results/s2.json) |
| S3 | Thiết kế phân loại ảnh theo lô, với tám câu trả lời trong tài liệu thiết kế. [Thiết kế](../../submission/s3/DESIGN.md) · [Sizing](../../submission/s3/design.yaml) · [Manifest nhận ảnh](../../submission/s3/manifests/ingest.yaml) · [Manifest GPU](../../submission/s3/manifests/classifier.yaml) |

## 4. Quyết định kỹ thuật

Tôi chọn batch inference 32 vì ưu tiên throughput xử lý ảnh theo lô. Lượt được export đạt khoảng 2.237 ảnh/s và p95 mỗi batch 12,14 ms trên một T4. Nếu SLO đầu cuối chặt hơn, tôi sẽ đo thêm thời gian gom batch và thời gian chờ, rồi kiểm tra lại batch size và số replica.

## 5. Khó khăn và cách xử lý

Colab từng kẹt khi cấp GPU T4. Tôi xác nhận phiên GPU đã hoạt động khi nvidia-smi hiện Tesla T4 và benchmark baseline chạy thành công. Số liệu S1 lấy từ phiên đo này.

## 6. Tự đánh giá

Repo có bằng chứng môi trường, benchmark S1, dự đoán và kết quả S2, cùng thiết kế S3. Hai lượt đo bổ sung đưa tốc độ tốt nhất lên 1,94× khi train và 3,02× khi inference. Bộ tự chấm đạt 67/67 điểm script. S2 và S3 vẫn dùng bản export S1 ban đầu để giữ đúng nguồn số liệu của các kết quả đã trình bày. Các giả định tải và SLO của S3 cần kiểm chứng bằng load test đầu cuối. [Các lượt đo bổ sung](../../submission/s1/OPTIMISE.md#đo-bổ-sung-trên-tesla-t4)

Tôi dùng Codex để tìm lỗi, sửa code S2, chạy kiểm tra trên laptop, chuẩn bị cấu hình S3 và biên tập các tài liệu từ số đo và các hướng tôi đã chọn. Tôi đã thực hiện benchmark S1 trên Colab và chọn cấu hình export.

## 7. Tài liệu tham khảo

Hướng dẫn và quy định Lab 17, cùng số liệu được xuất từ các lệnh của repo. [Hướng dẫn lab](../../README.md) · [Quy định](../../RULES.md) · [Rubric](../../RUBRIC.md)
