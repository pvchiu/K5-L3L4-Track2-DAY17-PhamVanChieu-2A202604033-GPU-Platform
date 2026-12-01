# Báo cáo cá nhân · Lab 17

> Đổi tên file theo `MSSV_HoTen.md`, điền thông tin thật và thay các đoạn hướng dẫn bên dưới bằng phần trình bày của bạn. Không dùng AI viết báo cáo thay mình. Các link có sẵn trỏ đến nơi bạn sẽ tạo bằng chứng; kiểm tra lại trước khi nộp.

## 1. Thông tin học viên

- Họ và tên:
- MSSV: 2A202604033
- Lớp: L3-Track2-H202
- Email: chieuchieupham1011@gmail.com
- Link repo bài nộp: https://github.com/pvchiu/K5-L3L4-Track2-DAY17-PhamVanChieu-2A202604033-GPU-Platform
- Ngày học Day17 theo lịch lớp: [Điền theo LMS]
- Môi trường S1 và laptop S2:
- Nguồn S1: số đo GPU của mình hoặc fixture dự phòng; ghi rõ lựa chọn và lý do.

## 2. Tóm tắt cách làm

Trình bày ngắn đường đi từ profile GPU đến cách chạy song song, policy scale và thiết kế ứng dụng. Nêu checkpoint đã hoàn thành, checkpoint chưa hoàn thành và giới hạn bằng chứng của mình.

## 3. Kết quả và bằng chứng

| Phần | Bằng chứng chính |
|---|---|
| S1 | [STACK](../../submission/s1/STACK.md) · [OPTIMISE](../../submission/s1/OPTIMISE.md) · [Export GPU](../../results/s1.json) |
| S2 | [Dự đoán trước matrix](../../submission/s2/predictions.yaml) · [FINDINGS](../../submission/s2/FINDINGS.md) · [Export S2](../../results/s2.json) |
| S3 | [DESIGN](../../submission/s3/DESIGN.md) · [Cấu hình](../../submission/s3/design.yaml) · [Nhận ảnh](../../submission/s3/manifests/ingest.yaml) · [Worker GPU](../../submission/s3/manifests/classifier.yaml) |

### S1 — GPU

Dẫn đến [STACK.md](../../submission/s1/STACK.md), [OPTIMISE.md](../../submission/s1/OPTIMISE.md) và [s1.json](../../results/s1.json). Ghi tag baseline, các tag tối ưu, tag được export và đường dẫn raw benchmark/profile tương ứng. Giải thích thay đổi không giúp ích trong OPTIMISE bằng số của chính mình.

### S2 — Cụm worker

Dẫn đến [dự đoán ban đầu](../../submission/s2/predictions.yaml), [FINDINGS.md](../../submission/s2/FINDINGS.md) và [s2.json](../../results/s2.json). Ghi commit lưu dự đoán trước matrix; chỉ ra bằng chứng spawn, matrix, scaling, shard và so sánh hai policy.

### S3 — Thiết kế scale

Ghi ứng dụng được chọn và vị trí trả lời tám câu hỏi trong [DESIGN.md](../../submission/s3/DESIGN.md). Nếu làm bonus, dẫn đến các lệnh, số đo và giải thích tương ứng.

## 4. Quyết định kỹ thuật

Quyết định tôi có thể giải thích khi vấn đáp là [quyết định]. Số liệu tôi dùng là [số, đơn vị và nguồn]. Nếu [điều kiện] thay đổi, tôi sẽ [điều chỉnh].

## 5. Khó khăn và cách xử lý

Colab từng kẹt khi cấp GPU T4. Tôi xác nhận phiên GPU đã hoạt động khi `nvidia-smi` hiện Tesla T4 và benchmark baseline chạy thành công.

## 6. Tự đánh giá

Đối chiếu CP1–CP5 và rubric. Dẫn kết quả tự kiểm, nêu các mục chưa đạt; phân biệt điểm script ước tính với điểm TA chưa chấm. Ghi công cụ AI đã dùng, mục đích và phần bạn tự kiểm chứng nếu có.

## 7. Tài liệu tham khảo

Liệt kê nguồn code, dữ liệu và tài liệu ngoài repo đã sử dụng, kèm link và phần được tham khảo. Nếu không dùng nguồn ngoài, ghi rõ.
