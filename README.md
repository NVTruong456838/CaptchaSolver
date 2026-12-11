# CaptchaSolver

Ứng dụng notebook Python dùng TensorFlow để huấn luyện mô hình nhận diện CAPTCHA gồm 4 ký tự.

## Tổng quan

- Đọc ảnh grayscale kích thước 200 x 80.
- Huấn luyện CNN với 4 đầu ra softmax, mỗi đầu dự đoán một ký tự.
- Tách tập train/validation theo tỷ lệ 80/20.
- Lưu mô hình và bảng ký tự sau khi huấn luyện.

## Cấu trúc dự án

```text
CaptchaSolver/
├── main.ipynb               # Notebook huấn luyện và dự đoán
├── requirements.txt         # Thư viện Python
├── data/
│   ├── captcha_model.keras  # Mô hình đã huấn luyện
│   ├── captcha_charset.npy  # Danh sách ký tự
│   └── *.png                # Dataset CAPTCHA
└── README.md
```

Mỗi tên ảnh trong `data/` được dùng làm nhãn CAPTCHA. Ví dụ: `2a3d.png` có nhãn `2a3d`.

## Yêu cầu

- Python 3.10 trở lên
- Jupyter Notebook hoặc JupyterLab
- Bộ nhớ và dung lượng ổ đĩa đủ lớn để xử lý khoảng 14.585 ảnh

## Cài đặt

Tạo và kích hoạt môi trường ảo:

```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Cài Jupyter:

```powershell
python -m pip install jupyter
```

## Sử dụng

Mở notebook:

```powershell
jupyter notebook main.ipynb
```

Chạy lần lượt các cell theo thứ tự để:

1. Đọc và tiền xử lý dữ liệu trong `data/`.
2. Tách charset và tạo tập train/validation.
3. Xây dựng và huấn luyện mô hình CNN.
4. Lưu `data/captcha_model.keras`.
5. Lưu `data/captcha_charset.npy`.
6. Đánh giá mô hình và thử nhận diện một ảnh.

Notebook có thể được chạy trên Google Colab, miễn là thư mục `data` được đặt cùng cấp hoặc trong thư mục làm việc được notebook tìm kiếm.

## Kiến trúc mô hình

- 4 khối Conv2D + BatchNormalization + MaxPooling.
- Flatten và Dense 512 với Dropout 0.5.
- 4 output, mỗi output là softmax cho toàn bộ charset.
- Tối ưu: Adam với learning rate `0.0001`.
- 50 epoch và EarlyStopping theo `val_loss`, patience 10.

## Kết quả huấn luyện

Phiên huấn luyện lưu trong notebook đã đạt:

- Độ chính xác từng ký tự trên validation: ~94.58% đến ~99.73%.
- Loss tổng validation cuối cùng: ~0.5655.

Các giá trị này có thể thay đổi tùy môi trường, thư viện và lần huấn luyện lại.

## Đánh giá

Sau khi huấn luyện, notebook tính độ chính xác đầy đủ của chuỗi CAPTCHA bằng cách yêu cầu cả 4 ký tự phải đúng đồng thời.
