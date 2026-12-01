# Kết quả S2

## Dự đoán và matrix

| Workload | Cách chạy | Dự đoán | Đo được |
|---|---|---:|---:|
| W1 | threads | 1.00× | 0.66× |
| W1 | processes | 4.00× | 2.85× |
| W1 | async | 0.80× | 0.61× |
| W2 | threads | 1.50× | 4.01× |
| W2 | processes | 2.00× | 2.21× |
| W2 | async | 0.90× | 1.00× |
| W3 | threads | 6.00× | 7.54× |
| W3 | processes | 4.00× | 5.98× |
| W3 | async | 5.00× | 7.95× |

[Dự đoán ban đầu](predictions.yaml) · [Matrix 8 worker](../../results/s2/matrix.json)

Tôi dự đoán W2 threads đạt 1,50×, còn matrix ghi 4,01×. Một cách giải thích là [vai trò của GIL và thư viện băm]. Hai chênh lệch đáng chú ý ở W1 và W3 là [số trước và sau] và có thể do [giải thích].

## Scaling W1

| Tiến trình | Thời gian (s) | Tăng tốc |
|---:|---:|---:|
| 1 | 2.04 | 1.00× |
| 2 | 1.19 | 1.71× |
| 4 | 0.73 | 2.81× |
| 8 | 0.69 | 2.96× |

[Amdahl — số đo gốc](../../results/s2/scale_w1_processes.json). Fit bình phương tối thiểu trên thời gian chuẩn hóa T(n)/T(1) cho s ≈ 0.196.

Với s ≈ 0,196, tôi hiểu [ý nghĩa và giới hạn của phép fit]. Tăng từ 4 lên 8 tiến trình giảm thời gian từ 0,73 xuống 0,69 giây. Tôi chọn 8 khi cần thời gian hoàn thành ngắn nhất và máy còn đủ tài nguyên.

## Chia dữ liệu và autoscale

[Shard](../../results/s2/shard.json) · [Mô phỏng CPU](../../results/s2/autoscale_cpu_sim.json) · [Mô phỏng queue](../../results/s2/autoscale_queue_sim.json) · [Export S2](../../results/s2.json)

| Policy | p95 chờ (s) | Worker-giây | Chi phí theo công thức lab |
|---|---:|---:|---:|
| cpu | 175 | 260 | 35778.2 |
| queue | 2 | 475 | 482 |

Khi so hai policy, tôi ưu tiên tổng chi phí theo công thức lab vì chỉ số này tính cả worker-giây và phần phạt chờ quá SLO. Chi phí giảm từ 35.778,2 với policy CPU xuống 482 với policy queue. Cold start ảnh hưởng đến thời điểm scale vì [giải thích].
