# Day 21 Submission — Nhóm g01 (DMS)

Repo: `K5-L2-Track2-DAY21-Ratdenghi-DMS`

## Phiên bản

| Thành phần | Phiên bản |
|---|---|
| CVAT | Community 2.75.0 (Windows) / 2.75.1 (macOS) |
| dms_lab | 1.1.0 (`pyproject.toml`) |
| Guideline | `dms-lab-v1.1` |
| Python | 3.11.9 (Windows), 3.12/3.13 (test) |

## Lệnh chạy lại

Chạy từ gốc repo sau khi đã cấu hình `CVAT_HOST` và `CVAT_TOKEN` trong `.env`.

```bash
# 0. Chuẩn bị dữ liệu và kiểm tra môi trường
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --cvat off

# 1. Tạo task trên CVAT (mỗi annotator tạo task của clip mình)
python -m dms_lab create-tasks --clips c1              # A — dry-run
python -m dms_lab create-tasks --clips c1 --apply      # A: state + landmark c1
python -m dms_lab create-tasks --clips c2 --apply      # B
python -m dms_lab create-tasks --clips c3 --apply      # C
python -m dms_lab create-tasks --clips c1 --replica 2 --apply   # D: overlap c1-r2

# 2. Lượt BEFORE: export, chuẩn hóa và kiểm tra
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# 3. Review: sao chép issues.csv thành review_log.csv rồi điền quyết định
Copy-Item -LiteralPath 'reports/before/issues.csv' -Destination 'qc/review_log.csv'

# 4. Lượt AFTER: sửa trên CVAT, export lại rồi chuẩn hóa/kiểm tra
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# 5. Overlap và đối chiếu
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# 6. Quyết định QC và phiếu QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv

# 7. Gom bài
New-Item -ItemType Directory -Force -Path 'submission/manifest','submission/exports','submission/normalized','submission/qc' | Out-Null
Copy-Item -LiteralPath 'data/manifests/clips.csv','data/manifests/frame_map.csv' -Destination 'submission/manifest'
Copy-Item -LiteralPath 'exports/before','exports/after','exports/overlap' -Destination 'submission/exports' -Recurse -Force
Copy-Item -Path 'work/after/*' -Destination 'submission/normalized' -Force
Copy-Item -LiteralPath 'reports/before','reports/after' -Destination 'submission/qc' -Recurse -Force
Copy-Item -LiteralPath 'qc/review_log.csv','qc/agreement.json','qc/qc_form.csv','qc/qc_summary.json','qc/qc_input_before.yaml','qc/qc_input_after.yaml' -Destination 'submission/qc'
```

ZIP `exports/` là annotations-only; `normalize` chỉ đọc ZIP, không sửa dữ liệu gốc.

## Cấu trúc bài nộp

| Thư mục / tệp | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` của nhóm |
| `exports/before/` | 6 ZIP before (3 state + 3 landmark, có c3) |
| `exports/after/` | 6 ZIP after (3 state + 3 landmark, có c3) |
| `exports/overlap/` | 2 ZIP overlap c1 (`-r2`) |
| `normalized/` | Toàn bộ đầu ra `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` từng lượt |
| `qc/review_log.csv` | 18 flag với trạng thái, quyết định và bằng chứng |
| `qc/agreement.json` | Kết quả `compare --intersect` (after vs overlap) |
| `qc/qc_form.csv`, `qc/qc_summary.json` | Phiếu QC và quyết định trước/sau |
| `qc/qc_input_before.yaml`, `qc/qc_input_after.yaml` | Số liệu đầu vào cho quyết định QC |

## Thành viên và đóng góp

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| Nguyễn Anh Tiến | Annotator + báo cáo | Gán c1: video + 4 ảnh (ảnh mặt thật quay nghiêng). Viết `report.md`: ca khó, số liệu trước/sau, cách phân xử, hạn chế. |
| Ngọc Mai | Annotator + reviewer flag | Gán c2: video + 4 ảnh (ảnh mặt thật bị che). Xem flag trong `report.html`, ghi ít nhất 3 dòng vào `qc/review_log.csv` trước khi ai sửa, chuyển flag cho chủ clip. |
| Lê Trung Sang | Annotator + data engineer | Gán c3: video + 4 ảnh (ảnh mặt thật biểu cảm mạnh). Gom ZIP, chạy `normalize`, `check`, `compare --intersect`, viết các file `qc_input_*.yaml` và chạy `qc`. |
| Vũ Tuyết Trinh | Annotator overlap + gom bài | Gán lại c1 độc lập (`--replica 2`: video + 3 ảnh tổng hợp, không xem bản của A). Tạo `submission/` và `submission/README.md` (lệnh chạy lại, phiên bản, bảng đóng góp), commit, push, gắn tag. |
| Lương Hoàng Bảo Trân | Guideline + điều phối QC | Không gán nhãn. Giữ guideline: trả lời thắc mắc của nhóm và ghi lại các quy ước đã thống nhất; chạy thử `normalize` và `check` trên `fixtures/public/` để đọc trước `report.html`. Phản xử chỗ A và D gán khác nhau ở c1 (dựa trên `qc/agreement.json`), điền `qc/qc_form.csv`, đưa số lỗi đã xác nhận từng tầng cho C. |
