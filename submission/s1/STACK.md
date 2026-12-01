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

Chuỗi môi trường tôi dùng đi từ Tesla T4 qua driver NVIDIA và CUDA đến PyTorch. PyTorch dùng cuDNN cho các phép toán như convolution.

- **Vai trò từng tầng.** GPU thực thi [loại công việc]. Driver và CUDA giúp PyTorch [vai trò]. cuDNN hỗ trợ [phép toán].
- **Tương thích driver.** Nếu wheel cần CUDA mới hơn mức driver hỗ trợ, biểu hiện có thể là [lỗi khi khởi tạo CUDA]. Lỗi thuộc tầng [tầng gây lỗi].
- **Tương thích kernel.** Nếu image chỉ có kernel cho sm_90, Tesla T4 có thể gặp [lỗi khi chạy kernel] vì [điều kiện tương thích].
