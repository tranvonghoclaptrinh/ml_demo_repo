## Chạy trên Windows
Cần Python 3.11 trở lên (khuyến nghị 3.12) và Node.js. Giải nén, mở PowerShell trong thư mục có server.js.
Cài thư viện một lần:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
npm ci
```

Terminal 1 — giữ chạy:

```powershell
.\.venv\Scripts\python.exe service/predict_service.py
```

Terminal 2 — cùng thư mục dự án, giữ chạy:

```powershell
npm start
```

Mở http://localhost:3000, nhập ví dụ:
- LotArea: 8500 sqft
- GrLivArea: 1500 sqft
- OverallQual: 6
- YearBuilt: 2005
- Neighborhood: CollgCr
- GarageType: Attchd

Bấm Dự đoán giá nhà. Có thể để trống: service điền trung vị/mode cho các thuộc tính thiếu. Kết quả bằng USD, từ mô hình XGBoost đã có của nhóm.

Kiểm tra service: http://127.0.0.1:5001/health trả status ok.
Dừng bằng Ctrl+C trong cả hai terminal.

