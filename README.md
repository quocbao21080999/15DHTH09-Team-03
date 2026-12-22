## 👥 Thành viên nhóm
## 👥 Thành viên nhóm

| Họ và tên | MSSV | Bài tập cá nhân |
|-----------|:----:|-----------------|
|     Phan Huỳnh Quốc Bảo      | 2001240038     |       [HocMay_BTCN_2001240038/](01_BaiTapCaNhan/HocMay_BTCN_2001240038/)          |
|         Trần Thanh Tâm  |   2001240425   |        [HocMay_BTCN_2001240425/](01_BaiTapCaNhan/HocMay_BTCN_2001240425/)         |
|     Lương Ánh Chi      |   2001240050   |       [HocMay_BTCN_2001240050/](01_BaiTapCaNhan/HocMay_BTCN_2001240050/)          |
|     Trương Hoài Bảo      |   2001240042   |                 |
# DA-01 · Cảnh báo sớm đột quỵ: học máy trên hồ sơ sức khỏe cộng đồng

Đồ án kết thúc học phần Học máy · Nhóm 03 · Lớp 15DHTH09.
Dữ liệu: *Stroke Prediction Dataset* (Kaggle, fedesoriano), 5.110 người × 12 cột, đột quỵ chiếm 4,9%.
Câu hỏi nghiên cứu: **giảm chiều bằng PCA (SVD tự viết) có giữ được khả năng phát hiện sớm đột quỵ của hồi quy logistic tự viết không, và cần tối thiểu bao nhiêu chiều?** Độ đo chính (chốt từ giai đoạn 0): **PR-AUC**.

## Chạy lại TOÀN BỘ kết quả và hình trong báo cáo: đúng ba lệnh

```bash
pip install -r requirements.txt
python experiments/chay.py --tat-ca      # ~3 phút; ghi số vào results/ (mỗi lần chạy lưu riêng, chạy lại sẽ tiếp tục chỗ dở)
python analysis/ve_hinh.py               # sinh mọi hình trong figures/ từ results/ (kèm hình khám phá E1-E9)
```
Dữ liệu gốc đã đặt sẵn tại `data/raw/healthcare-dataset-stroke-data.csv` (Kaggle cần đăng nhập nên không tải tự động được; không cần internet để chạy).

Kiểm thử bắt buộc (bản tự viết khớp scikit-learn, không rò rỉ dữ liệu, API ứng dụng): `python -m pytest tests -q` → 26 bài kiểm thử.
Báo cáo PDF: `python analysis/tao_bao_cao.py` → `baocao.pdf` (đọc từ `results/` và `figures/`).

## Cấu trúc
| Thư mục | Nội dung |
|---|---|
| `data/` | `nap.py` nạp dữ liệu, `tien_xu_ly.py` làm sạch/mã hoá/chuẩn hoá **khớp chỉ trên tập huấn luyện** |
| `models/` | `logistic_tu_viet.py` (Newton-Raphson và hạ gradient), `giam_chieu.py` (PCA qua SVD, LDA Fisher), `do_do_tu_viet.py` (PR-AUC, ROC-AUC, ARI, NMI, hệ số bóng), `doi_chieu.py` (bản scikit-learn để kiểm chứng) |
| `experiments/` | `cau_hinh.py` (MỌI siêu tham số và hạt giống ở một chỗ), `chay.py` |
| `analysis/` | `kham_pha.py`, `ve_hinh.py` (hình từ `results/`), `tuong_phan.py`, `ve_wireframe.py`, `tao_bao_cao.py` |
| `tests/` | `test_thuat_toan.py`, `test_ung_dung.py`, `smoke_giao_dien.js` |
| `results/` | `.csv`, `.npz`, `.json` kết quả (có commit) |
| `app/` | ứng dụng web 6 màn hình, xem `app/README_APP.md` |
| `docs/` | tóm tắt giai đoạn 0, wireframe, mô tả người dùng, khai báo AI, tương phản màu |
| `nhom/` | mẫu biên bản họp, bảng phân công, tự thuật (nhóm điền thông tin thật) |

## Hạt giống và số lần chạy
`HAT_GIONG = 20262027`; lần chạy thứ i dùng hạt giống `HAT_GIONG + i`, i = 0…4 (20262027…20262031). Mọi con số báo cáo là trung bình ± độ lệch chuẩn của 5 lần chạy; mỗi lần chia lại dữ liệu 80/20 phân tầng.
