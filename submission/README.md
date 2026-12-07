# Day 21 DMS: bài nộp nhóm g01

Nhóm Ratdenghi, gói đề `day21-g01`, `driver_id = drv-g01`, 3 clip (`g01-c1`, `g01-c2`, `g01-c3`) và 12 ảnh landmark.
Số liệu trước và sau khi sửa, cách phân xử và hạn chế nằm trong [report.md](report.md).

## Phiên bản

| Thành phần | Phiên bản | Ghi chú |
|---|---|---|
| CVAT Community | 2.75.0 (Windows), 2.75.1 (macOS) cho c1–c3; 2.83.0 cho bản độc lập c1 `-r2` (máy D) | Toolkit được chạy thử trên 2.75. Trên 2.83.0, `preflight --cvat on` cho 0 FAIL, chỉ cảnh báo phiên bản |
| Toolkit `dms_lab` | 1.1.0 | |
| Guideline | `dms-lab-v1.1` | Schema `bai3-v1+lab-v1.1`: 50 điểm, 7 cụm, trái/phải theo ảnh |
| Python | 3.11.9 (máy C); 3.13.1 (máy D) | |
| FFmpeg | 9.1 (máy D) | |

## Nội dung thư mục

| Đường dẫn | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` của gói nhóm; cột `task_id` của c3 do `create-tasks` điền trên máy C |
| `exports/before/` | 6 ZIP annotations-only lượt 1 (3 state, 3 landmark) |
| `exports/after/` | 6 ZIP annotations-only sau khi sửa |
| `exports/overlap/` | 2 ZIP gán độc lập c1, đuôi `-r2` |
| `normalized/` | Đầu ra `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` của từng lượt |
| `qc/review_log.csv` | Flag đã review: `status`, `reviewer`, `decision`, `evidence_ref` |
| `qc/agreement.json` | `compare --intersect` giữa bản của A (sau khi sửa) và bản độc lập của D trên c1 |
| `qc/qc_input_before.yaml`, `qc/qc_input_after.yaml` | Số mẫu và số lỗi đã xác nhận theo từng tầng, đầu vào của `qc` |
| `qc/qc_form.csv`, `qc/qc_summary.json` | Phiếu QC (A1–A8, B1–B7) và quyết định Release/Hold/Rework trước/sau |
| `report.md` | Ca khó, số liệu trước/sau, phân xử, hạn chế |

## Chạy lại từ bài nộp

Chạy ở gốc repo. Không cần video, ảnh hay CVAT: mọi kết quả dựng lại từ ZIP và manifest trong `submission/`.

```sh
python -m pip install -r requirements.txt

# Lượt 1, trước khi sửa
python -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out rerun/work/before
python -m dms_lab check --input rerun/work/before --out rerun/qc/before

# Sau khi sửa
python -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out rerun/work/after
python -m dms_lab check --input rerun/work/after --out rerun/qc/after

# Đồng thuận trên c1: A (sau khi sửa) so với bản độc lập của D
python -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out rerun/work/overlap
python -m dms_lab compare --ref rerun/work/after --pred rerun/work/overlap --intersect --out rerun/qc/agreement.json

# Quyết định QC
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out rerun/qc/qc_summary.json
```

So `rerun/qc/` với `submission/qc/`: hai bên phải cho cùng số flag, cùng chỉ số đồng thuận và cùng quyết định.

## Quy trình nhóm đã chạy

```sh
# Mỗi người gán, trên máy mình
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on
python -m dms_lab create-tasks --clips c1 --apply              # A; B dùng c2, C dùng c3
python -m dms_lab create-tasks --clips c1 --replica 2 --apply  # D, bản độc lập

# A, B, C: export lượt 1 và tự kiểm
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# C: gom 6 ZIP lượt 1, chạy lại normalize và check; B review vào qc/review_log.csv
# A, B, C: sửa trên CVAT, export vào thư mục mới
python -m dms_lab export --out exports/after
# C: gom 6 ZIP sau khi sửa
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# D: export bản độc lập; C: đo đồng thuận
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# E: phiếu QC; B và C: quyết định QC
python -m dms_lab qc --form-template qc/qc_form.csv
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

Mỗi người gán trên CVAT của máy mình. Giữa các máy chỉ chuyển ZIP annotations-only qua kênh riêng của nhóm.
D gán bản độc lập c1 bằng tay và không xem bản của A cho tới khi C chạy `compare`.

## Dữ liệu và quyền

- Bài nộp không có ảnh, video, gói đề hay thông tin đăng nhập CVAT.
- Trong mọi ZIP, giá trị `username` và `email` của `<owner>`/`<assignee>` đã được xoá. Tên task, số frame và nhãn giữ nguyên.
- Vì ZIP đã được làm sạch, `normalized/`, `qc/before/`, `qc/after/` và `qc/agreement.json` được tạo lại trên máy D từ chính các ZIP trong thư mục này. Số flag, chỉ số đồng thuận và quyết định QC giống hệt lần chạy của C; chỉ mã `sha256` của ZIP nguồn thay đổi.
- `review_url` trong `issues.csv` trỏ tới `localhost:8080`, chỉ mở được trên máy có task tương ứng.
- 3 ảnh mặt thật thuộc dataset LaPa (Liu et al., AAAI 2020), chỉ dùng cho bài lab theo giấy phép phi thương mại, không phát lại.

## Bảng đóng góp

| Thành viên | Vai | Đóng góp |
|---|---|---|
| A: Nguyễn Anh Tiến | Annotator c1, báo cáo | Gán c1 (video và 4 ảnh landmark, gồm ảnh thật mặt nghiêng), sửa flag c1, viết `report.md` |
| B: Ngọc Mai | Annotator c2, reviewer | Gán c2 (video và 4 ảnh, gồm ảnh thật bị che), review flag và ghi `qc/review_log.csv`, chuyển flag cho chủ clip |
| C: Lê Trung Sang | Annotator c3, data engineer | Gán c3 (video và 4 ảnh, gồm ảnh thật biểu cảm mạnh), sửa flag c3, gom ZIP, chạy `normalize`, `check`, `compare`, viết `qc_input_*.yaml`, chạy `qc`, đóng gói bài |
| D: Vũ Tuyết Trinh | Annotator độc lập c1, gom bài | Gán độc lập c1 (video và 3 ảnh tổng hợp, task `-r2`, không xem bản của A), làm sạch ZIP, chạy lại toàn bộ để đối chiếu, viết README, commit, push, gắn tag |
| E: Lương Hoàng Bảo Trân | Guideline, phân xử, QC | Không gán nhãn. Giữ guideline và các quy ước đã thống nhất, phân xử chỗ A và D khác nhau trên c1, điền `qc/qc_form.csv`, đưa số lỗi đã xác nhận theo tầng cho C |
