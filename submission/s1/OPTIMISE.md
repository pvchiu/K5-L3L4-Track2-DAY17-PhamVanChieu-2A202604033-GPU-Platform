# Tối ưu pipeline trên T4

[Profile baseline](../../results/s1/profile_baseline_summary.json) ghi trung vị 9.16 ms chờ dữ liệu và 23.23 ms chuyển dữ liệu + tính toán mỗi bước.

| Tag | Train (ảnh/s) | Inference (ảnh/s) | p95 mỗi batch (ms) | Khớp dự đoán |
|---|---:|---:|---:|---:|
| [baseline](../../results/s1/bench_baseline.json) | 732 | 1723 | 4.23 | 100% |
| [train-batch32](../../results/s1/bench_train-batch32.json) | 1123 | 1863 | 4.12 | 100% |
| [train-batch32-workers2](../../results/s1/bench_train-batch32-workers2.json) | 1208 | 1808 | 8.30 | 100% |
| [train-batch32-workers2-infer32](../../results/s1/bench_train-batch32-workers2-infer32.json) | 1213 | 2237 | 12.14 | 100% |


- **Batch train.** Profile cho thấy thời gian chuyển dữ liệu và tính toán lớn hơn thời gian chờ dữ liệu. Tôi tăng batch train từ 16 lên 32 để kiểm tra liệu xử lý nhiều ảnh mỗi bước có giảm chi phí điều phối trên mỗi ảnh hay không. Tốc độ train tăng từ 732 lên 1.123 ảnh/s. Phép đo gộp truyền dữ liệu và tính toán nên chưa xác định được mỗi yếu tố đóng góp bao nhiêu.
- **Worker.** Baseline chờ dữ liệu khoảng 9,16 ms mỗi bước, nên tôi thử hai worker để chuẩn bị ảnh song song. So với lượt ngay trước, train tăng từ 1.123 lên 1.208 ảnh/s. Thay đổi này bất lợi cho độ trễ inference trong lần đo: p95 tăng từ 4,12 lên 8,30 ms, còn throughput giảm từ 1.863 xuống 1.808 ảnh/s. Chi phí điều phối và độ dao động khi lấy batch là các giả thuyết cần đo thêm.
- **Batch inference và export.** Tôi chọn [lượt đã export](../../results/s1.json) vì ưu tiên throughput cho xử lý ảnh theo lô. Khi tăng batch inference từ 16 lên 32, throughput tăng từ 1.808 lên 2.237 ảnh/s và p95 mỗi batch tăng từ 8,30 lên 12,14 ms. Tôi chấp nhận độ trễ mỗi batch cao hơn để xử lý được nhiều ảnh hơn mỗi giây.

## Đo bổ sung trên Tesla T4

| Tag | Train (ảnh/s) | Inference (ảnh/s) | Khớp dự đoán |
|---|---:|---:|---:|
| [train-batched-preprocess](../../results/s1/bench_train-batched-preprocess.json) | 1.418,51 | 3.992,22 | 100% |
| [infer-batch128-fp16-persistent-workers](../../results/s1/bench_infer-batch128-fp16-persistent-workers.json) | 1.398,21 | 5.206,01 | 100% |

Lượt train FP32 gộp chuyển kiểu và chuẩn hóa ảnh theo batch, đạt 1,94× tốc độ baseline. Loss trung bình cuối epoch bằng 89,75% baseline. Cấu hình này dùng batch inference 128, FP32 và không giữ worker giữa các lượt duyệt.

Lượt inference nhanh nhất dùng batch 128, chuẩn hóa theo batch, model FP16 và hai worker được tái sử dụng giữa lượt warmup và lượt tính giờ. Throughput đạt 3,02× baseline. p95 mỗi batch là 19,21 ms và cold start là 0,424 s. Code hiện tại tương ứng lượt này.

[Export S1 ban đầu](../../results/s1.json) vẫn là nguồn số liệu cho mô phỏng S2 và sizing S3 đã thực hiện.
