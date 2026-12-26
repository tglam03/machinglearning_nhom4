# Hướng dẫn Cài đặt & Sử dụng Dự án

**Tên dự án:** Hệ thống Dự đoán Nguy cơ Bỏ học của Sinh viên (`EduRisk`)  
**Dataset:** [UCI — Predict Students' Dropout and Academic Success](https://archive.ics.uci.edu/dataset/697) (4.424 sinh viên · 36 đặc trưng đầu vào · 3 nhãn: `Dropout`, `Enrolled`, `Graduate`)  
**Công nghệ chính:** Python 3.10+ · Scikit-learn · XGBoost · LightGBM · Imbalanced-learn (SMOTE) · SHAP · Plotly · Streamlit

---

## 1. Yêu cầu hệ thống & Extension khuyên dùng

* **Python:** Phiên bản **3.10 – 3.12 bản chính thức** (đã kiểm thử với `Python 3.12.10`; **không** dùng bản alpha/beta).
* **RAM:** Tối thiểu 4 GB.
* **Extension nên cài trong VS Code / IDE (nếu dùng IDE):**
  * **Python** (`ms-python.python`) & **Pylance** (`ms-python.vscode-pylance`): chọn interpreter `.venv`, chạy và debug file `.py`.
  * **Jupyter** (`ms-toolsai.jupyter`): cần khi muốn mở và chạy trực tiếp các file `.ipynb` trong `notebooks/`.
  * *(Tuỳ chọn)* **Rainbow CSV** (`mechatroner.rainbow-csv`): xem nhanh các file `.csv` (lưu ý `data/raw/dataset.csv` dùng dấu `;`).

---

## 2. Cấu trúc thư mục

```text
├── app/
│   ├── app.py                   # Điểm vào chính của Web App Streamlit
│   ├── common.py                # Loader có cache, biểu đồ Plotly, form nhập liệu, khuyến nghị
│   ├── .streamlit/config.toml   # Cấu hình theme Sáng/Tối và font chữ
│   ├── assets/                  # Logo và icon của ứng dụng
│   └── app_pages/
│       ├── overview.py          # Trang Tổng quan
│       ├── predict.py           # Trang Dự đoán cá nhân (kèm giải thích Shapley & What-if)
│       ├── batch.py             # Trang Dự đoán hàng loạt từ file CSV
│       ├── eda.py               # Trang Khám phá dữ liệu (EDA)
│       └── models.py            # Trang Đánh giá & so sánh 10 mô hình
├── data/
│   ├── raw/dataset.csv          # Dataset gốc từ UCI (dùng dấu ;)
│   └── processed/               # Dữ liệu train/test đã chia & resample
├── models/                      # 10 mô hình .pkl + best_model.pkl + pipeline + config + bảng so sánh
├── notebooks/                   # 06 notebook phân tích từ EDA đến SHAP (01 → 06)
├── reports/figures/             # Ảnh biểu đồ đánh giá (confusion_matrix.png, roc_curves.png, ...)
├── src/                         # Mã nguồn xử lý dữ liệu, huấn luyện, đánh giá, dự đoán & vẽ biểu đồ
├── requirements.txt             # Danh sách thư viện Python cần cài
├── run_pipeline.py              # Script huấn luyện lại toàn bộ pipeline
├── README.md                    # Giới thiệu tổng quan dự án
└── HUONG_DAN.md                 # Tài liệu hướng dẫn chi tiết (file này)
```

---

## 3. Cài đặt môi trường (Windows)

### Bước 1: Clone repository

```powershell
git clone https://github.com/tglam03/machinglearning_nhom4.git
cd machinglearning_nhom4
```

### Bước 2: Tạo môi trường ảo `.venv`

```powershell
python -m venv .venv
```

> **Lưu ý nếu Windows báo lỗi `Python was not found...` (nhảy ra Microsoft Store):**
> * Đảm bảo bạn đã cài Python bản chính thức và tick **Add python.exe to PATH** khi cài (sau khi cài cần mở lại terminal/VS Code).
> * Hoặc tắt 2 mục `python.exe` / `python3.exe` trong **Settings → Apps → Advanced app settings → App execution aliases**.
> * Hoặc gọi trực tiếp bằng đường dẫn tới `python.exe` đã cài, ví dụ:
>   `& "C:\Users\admin\AppData\Local\Programs\Python\Python312\python.exe" -m venv .venv`

### Bước 3: Cài đặt các thư viện cần thiết

Bạn có thể kích hoạt `.venv` rồi cài, hoặc chạy thẳng qua `python.exe` trong `.venv` (khuyên dùng trên PowerShell để tránh lỗi chặn script):

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Nếu muốn kích hoạt `.venv` để gõ lệnh ngắn gọn (`python`, `pip`, `streamlit`):

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

*(Nếu PowerShell chặn `Activate.ps1`, chạy `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` một lần, hoặc dùng Command Prompt `cmd` với `.\.venv\Scripts\activate.bat`.)*

---

## 4. Hướng dẫn chạy dự án

### Cách 1: Chạy Web App ngay (Khuyên dùng)

Trong repo **đã có sẵn** `data/raw/dataset.csv`, `data/processed/*` và các mô hình đã huấn luyện trong `models/`, nên bạn có thể mở web app ngay:

```powershell
.\.venv\Scripts\streamlit.exe run app/app.py
```

*(Hoặc `streamlit run app/app.py` nếu đã kích hoạt `.venv`.)*

* **Lần chạy đầu tiên**, nếu terminal hiện hỏi:
  `Welcome to Streamlit! ... Email:`
  Bạn **không cần nhập email** — chỉ cần **để trống và bấm `Enter`**.
* Mở trình duyệt tại địa chỉ: **`http://localhost:8501`**
* Để dừng server: nhấn `Ctrl + C` trong terminal.

#### Các chức năng trên Web App
1. **Tổng quan:** Xem chỉ số tổng hợp, cách hệ thống ra quyết định và lối tắt tới các trang.
2. **Dự đoán cá nhân:** Nhập 36 thông tin của sinh viên (hoặc chọn hồ sơ mẫu), xem xác suất từng lớp (`Dropout` / `Enrolled` / `Graduate`), mức rủi ro theo ngưỡng, giải thích đóng góp theo nhóm đặc trưng (Shapley), mô phỏng *What-if* và khuyến nghị can thiệp.
3. **Dự đoán hàng loạt:** Tải lên file `.csv` (tự nhận dấu `,`, `;` hoặc tab), lọc danh sách theo mức rủi ro/ngành, đối chiếu nếu có cột `Target` và xuất kết quả ra `.csv`.
4. **Khám phá dữ liệu:** Trực quan hóa tỷ lệ bỏ học theo tài chính, kết quả học tập, ngành học, nhân khẩu học kèm bộ lọc.
5. **Đánh giá mô hình:** Bảng xếp hạng 10 thuật toán (CV & Test), ma trận nhầm lẫn, đường cong ROC, thử thay đổi ngưỡng cảnh báo trực tiếp và độ quan trọng đặc trưng.

---

### Cách 2: Huấn luyện lại toàn bộ mô hình (`run_pipeline.py`)

Nếu bạn muốn train lại mô hình từ `data/raw/dataset.csv` và cập nhật lại toàn bộ file trong `data/processed/`, `models/`, `reports/figures/`:

```powershell
# Chạy toàn bộ 10 mô hình (CV 5-fold, mất khoảng 1.5 – 2 phút)
.\.venv\Scripts\python.exe run_pipeline.py
```

Tuỳ chọn chạy nhanh hoặc chọn mô hình cụ thể:

```powershell
# Chỉ train một số mô hình cụ thể với 3-fold CV
.\.venv\Scripts\python.exe run_pipeline.py --models XGBoost LightGBM --cv 3

# Thay đổi tỷ lệ tập test (mặc định 0.2)
.\.venv\Scripts\python.exe run_pipeline.py --test-size 0.2
```

**Quy trình 5 bước của pipeline (chống rò rỉ dữ liệu):**
1. Đọc & kiểm tra chất lượng dữ liệu từ `data/raw/dataset.csv`, mã hóa nhãn `Dropout=0`, `Enrolled=1`, `Graduate=2`.
2. Chia tập Train/Test theo tỷ lệ stratified (mặc định 80/20), fit scaler trên tập Train và chỉ áp dụng SMOTE trên tập Train.
3. Đánh giá 10 mô hình bằng Cross-Validation (Scaler + SMOTE nằm trong từng fold), tìm ngưỡng `P(Dropout)` tối ưu F1-macro với điều kiện `Recall(Dropout) ≥ 0.78`.
4. Chọn mô hình tốt nhất dựa **duy nhất trên kết quả CV** (hiện tại là **LightGBM** với ngưỡng `0.45`).
5. Lưu 10 file `.pkl`, `best_model.pkl`, `preprocessing_pipeline.pkl`, `model_comparison.csv`, `predict_config.json` và biểu đồ đánh giá (`confusion_matrix.png`, `roc_curves.png`).

---

### Cách 3: Chạy các Jupyter Notebook

Nếu muốn xem quy trình phân tích và thử nghiệm từng bước:

```powershell
.\.venv\Scripts\jupyter.exe notebook
```

Chạy lần lượt các file trong `notebooks/` theo thứ tự từ `01` đến `06`:
1. `01_EDA_basic.ipynb` — Thống kê mô tả dữ liệu
2. `02_EDA_visual.ipynb` — Trực quan hóa nâng cao
3. `03_Preprocessing.ipynb` — Tiền xử lý dữ liệu & SMOTE
4. `04_Modeling.ipynb` — Huấn luyện mô hình
5. `05_Evaluation.ipynb` — Đánh giá mô hình
6. `06_Interpretation.ipynb` — Phân tích giải thích mô hình (SHAP)

---

## 5. Lưu ý về các file `.pkl` trong `models/`

* Các file như `decision_tree.pkl`, `lightgbm.pkl`, `best_model.pkl`, `preprocessing_pipeline.pkl` là **file nhị phân** được lưu bằng `joblib` — không thể mở đọc trực tiếp dạng văn bản trong editor.
* Các file này được `run_pipeline.py` tạo ra và được web app trong `app/` tự động nạp lên khi chạy. Để xem thông số đánh giá ở dạng bảng, hãy mở `models/model_comparison.csv`.
