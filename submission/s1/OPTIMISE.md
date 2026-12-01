# Tối ưu pipeline trên T4

[Profile baseline](../../results/s1/profile_baseline_summary.json) ghi trung vị 9.16 ms chờ dữ liệu và 23.23 ms chuyển dữ liệu + tính toán mỗi bước.

| Tag | Train (ảnh/s) | Inference (ảnh/s) | p95 mỗi batch (ms) | Khớp dự đoán |
|---|---:|---:|---:|---:|
| [baseline](../../results/s1/bench_baseline.json) | 732 | 1723 | 4.23 | 100% |
| [train-batch32](../../results/s1/bench_train-batch32.json) | 1123 | 1863 | 4.12 | 100% |
| [train-batch32-workers2](../../results/s1/bench_train-batch32-workers2.json) | 1208 | 1808 | 8.30 | 100% |
| [train-batch32-workers2-infer32](../../results/s1/bench_train-batch32-workers2-infer32.json) | 1213 | 2237 | 12.14 | 100% |

- **Batch train.** Từ profile, tôi thử tăng batch train lên 32 để kiểm tra [giả thuyết]. Kết quả [trước và sau] phù hợp với [cách giải thích].
- **Worker.** Tôi thử 2 worker để kiểm tra [giả thuyết]. Thay đổi này không giúp mục tiêu [chỉ số] vì số đo chuyển từ [trước] sang [sau].
- **Batch inference và export.** Tôi chọn [lượt đã export](../../results/s1.json) vì ưu tiên throughput cho xử lý ảnh theo lô. Khi tăng batch inference từ 16 lên 32, throughput tăng từ 1.808 lên 2.237 ảnh/s và p95 mỗi batch tăng từ 8,30 lên 12,14 ms. Tôi chấp nhận độ trễ mỗi batch cao hơn để xử lý được nhiều ảnh hơn mỗi giây.
