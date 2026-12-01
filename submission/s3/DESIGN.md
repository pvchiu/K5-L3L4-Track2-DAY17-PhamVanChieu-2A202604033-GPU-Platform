# Phân loại ảnh kiện hàng theo lô

| Đầu vào thiết kế | Giá trị |
|---|---|
| Tải đỉnh giả định | 30 kho × 100 ảnh trong 1 giây = 3.000 ảnh/s |
| SLO giả định | p95 dưới 2 giây từ lúc nhận ảnh đến khi có nhãn |
| Replica ở đỉnh | 5 tầng nhận ảnh, 2 tầng GPU |
| Cold start | S1 đo 0,272 s cho model; S3 giả định 5 s cho worker khi triển khai |
| Chi phí GPU giả định | 24–48 GPU-giờ/ngày ở hai mức cấu hình |

[Số liệu và cấu hình](design.yaml) · [Kết quả S1](../../results/s1.json) · [Kết quả S2](../../results/s2.json)

1. **Ứng dụng và tải.** [Điền] Ai dùng kết quả, vì sao tải theo đợt và SLO phù hợp?
2. **Nút thắt.** [Điền] Phân loại từng tầng theo CPU, GPU hoặc I/O và giải thích một số đo từ mỗi phần S1, S2.
3. **Sizing.** [Điền] Trình bày phép tính replica, L = λW và số ảnh đến trong thời gian khởi động λT_cold.
4. **Kiến trúc.** Luồng xử lý là nhận ảnh → hàng đợi → worker GPU → kết quả. Tôi làm nóng trước 2 worker GPU vì [so sánh cold start với SLO]. Khi tuổi ảnh cũ nhất tăng quá ngân sách chờ, tôi giới hạn tốc độ nhận theo từng kho để một kho không lấp đầy hàng đợi.
5. **GPU.** [Điền] Giải thích lựa chọn T4, cấp GPU riêng và quota nếu nhiều kho hoặc nhóm dùng chung.
6. **Manifest.** [Điền] Giải thích các resource và điều kiện readiness. [Tầng nhận ảnh](manifests/ingest.yaml) · [Worker GPU](manifests/classifier.yaml)
7. **Sự cố.** [Điền] Giải thích tín hiệu phát hiện và cách phản ứng cho ba tình huống trong YAML.
8. **Chi phí.** [Điền] Giải thích giả định giá và chi phí mỗi 1.000 ảnh. Tôi giữ 1 GPU lúc tải thấp và 2 GPU trước đợt cao điểm. Phương án rẻ hơn là [cách giãn tải hoặc đổi lịch], đổi lại [tác động lên người dùng].
