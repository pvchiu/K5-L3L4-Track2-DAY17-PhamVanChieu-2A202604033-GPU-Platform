# Stack GPU trên Colab

| Thành phần | Giá trị đã ghi nhận |
|---|---|
| GPU | Tesla T4 (15360 MiB) |
| Compute capability | 7.5 |
| Driver NVIDIA | 580.82.07 |
| CUDA của bản PyTorch | 13.0 |
| PyTorch | 2.14.1+cu130 |
| cuDNN (mã phiên bản) | 92800 |

[Nguồn cấu hình GPU](../../results/env.json)


Tesla T4 thực thi các kernel song song. Driver NVIDIA quản lý thiết bị và cung cấp giao diện để CUDA gửi lệnh xuống GPU. CUDA runtime hỗ trợ cấp phát bộ nhớ, truyền dữ liệu và khởi chạy kernel. PyTorch điều phối tensor và mô hình, còn cuDNN cung cấp các phép toán tối ưu như convolution.

Nếu bản CUDA mà wheel PyTorch sử dụng yêu cầu driver mới hơn driver đang có, PyTorch có thể báo lỗi driver quá cũ khi khởi tạo CUDA. Đây là vấn đề giữa driver và CUDA runtime.

Tesla T4 có compute capability 7.5. Nếu image chỉ chứa mã máy GPU biên dịch cho sm_90 và thiếu mã tương thích với sm_75, khởi chạy kernel trên T4 có thể báo lỗi `no kernel image is available for execution on the device`.
