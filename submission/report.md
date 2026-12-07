# Báo cáo Day 21 — Nhóm g01 (DMS)

## 1. Mục tiêu và phạm vi

Nhóm g01 gán nhãn 3 clip lái xe tổng hợp (`g01-c1`, `g01-c2`, `g01-c3`) theo guideline `dms-lab-v1.1`: trạng thái khuôn mặt theo frame (mắt, miệng, đầu, gaze, các biến sự kiện), sự kiện có khoảng thời gian, và 50 điểm mốc trên 12 ảnh (9 ảnh tổng hợp + 3 ảnh LaPa). Mỗi clip do một annotator phụ trách; clip c1 có thêm một lượt gán độc lập `-r2` để đo mức đồng thuận.

Quy trình: export annotations-only → `normalize` → `check` (lượt before) → review trên CVAT và sửa → export/normalize/check lại (lượt after) → `compare --intersect` giữa after và overlap → `qc` ra quyết định. Toàn bộ ZIP trong bài nộp là annotations-only, không kèm ảnh/video.

## 2. Số liệu trước và sau khi sửa

### 2.1 Flag tự động (`reports/*/summary.json`)

| Chỉ số | Before | After |
|---|---|---|
| Tổng flag | 10 | 1 |
| `error` | 8 | 0 |
| `review` | 2 | 1 |
| `blocker` | 0 | 0 |
| Frame state là `unknown` (bất kỳ trường) | 509 / 1440 | 75 / 1440 |
| Sự kiện confirmed / pending | 5 / 1 | 3 / 1 |

Flag before gồm: `BAD_GROUP` ×4 (c3, c3r), `EVENT_STATE_CONFLICT` ×2 (c1), `MULTIPLE_DRIVER` ×1 (c1), `EYE_AGGREGATE_MISMATCH` ×1 (c3), `UNKNOWN_NO_REASON` ×1 (c3), `EVENT_DURATION` ×1 (c1). Sau khi sửa chỉ còn `EVENT_DURATION` tại c1 frame 468–479: sự kiện `eyes_closed` bị cắt bởi biên clip, dài 12 frame (< 0,5 s), được giữ `pending` theo quy tắc chứ không phải lỗi dương tính.

### 2.2 Tỷ lệ lỗi xác nhận theo tầng (`qc/qc_summary.json`)

| Tầng | Mẫu | Before | After |
|---|---|---|---|
| A — frame state | 1440 | 960 lỗi (66,7 %) | 0 (0 %) |
| A — điểm landmark | 600 | 200 lỗi (33,3 %) | 0 (0 %) |
| B — sự kiện | 9 | 2 lỗi (22,2 %) | 0 (0 %) |

Quyết định: **before = Hold** (thiếu reference/gold đã phân xử và còn critical chưa xử lý); **after = Release** (mọi tầng ≤ 5 %, không còn lỗi critical/hệ thống, review hoàn tất).

### 2.3 Đồng thuận after vs overlap (`qc/agreement.json`)

`compare --intersect` so sánh lượt after với lượt gán độc lập `-r2` trên phần giao (480 frame của c1 và 3 ảnh chung). Đây là **đồng thuận giữa hai annotator**, không phải độ chính xác so với gold.

| Hạng mục | Kết quả |
|---|---|
| State — eye_left, eye_right, eye, head, gaze, yawn_event, phone_event | Agreement 1.0; macro-F1 1.0 |
| State — mouth | Agreement 0,9375; macro-F1 0,662; `yawn` F1 = 0 (29 frame `yawn` bị gán `other_open`) |
| State — eyes_closed_event | Agreement 0,9407; macro-F1 0,751; recall `true` 0,364 |
| Frame có ít nhất một lỗi | 66 / 480 (13,75 %) |
| Event | TP 1, FN 1, FP 0; precision 1,0, recall 0,5, F1 0,667; không vi phạm biên |
| Landmark | 150 điểm so được, 72 trong dung sai, 78 lỗi điểm (52 %); NME 0,171 |

## 3. Phân tích

- Hai lỗi cấu trúc lớn nhất ở lượt before là `BAD_GROUP` (7 skeleton không có group trên ảnh c3/c3r) và `MULTIPLE_DRIVER` (2 track tài xế trên toàn clip c1). Cả hai đã được sửa và biến mất khỏi báo cáo after.
- `EVENT_STATE_CONFLICT` tại c1 (mouth=yawn kéo dài nhưng `yawn_event=false`) là lỗi logic giữa state và event, đã sửa bằng cách bật `yawn_event` đúng khoảng.
- `EYE_AGGREGATE_MISMATCH` tại c3 (eye=open trong khi mắt trái bị che) và `UNKNOWN_NO_REASON` (gaze unknown không có lý do) đã sửa theo hướng `occluded`/`review_reason`.
- Ở lượt after, phần lớn trường state đạt đồng thuận tuyệt đối. Bất đồng còn lại tập trung ở `mouth`/`yawn` và `eyes_closed_event` tại c1: người gán độc lập gán 29 frame yawn thành `other_open`, và bỏ sót một sự kiện `eyes_closed` (18–33) mà lượt after có. Đây là khác biệt biên/định nghĩa cần thống nhất, không phải lỗi checker.
- Landmark có NME 0,171 và 52 % điểm ngoài dung sai 5 px (mặt tổng hợp) / 20 px (bị che). Sai số chủ yếu ở các ảnh khó (che một phần, góc mặt), cho thấy tiêu chí đặt điểm cần luyện thêm; đây là điểm yếu rõ nhất của bài.

## 4. Hạn chế

- `compare` chỉ đo trên phần giao của c1 (480 frame, 3 ảnh), không đại diện cho c2/c3 và không phải gold đã phân xử.
- Số liệu QC dựa trên mẫu kiểm tra (1440 frame, 600 điểm, 9 sự kiện) và quyết định ở mức checker; một số flag được xác nhận đã hết trong báo cáo nhưng chưa đối chiếu lại trực tiếp toàn bộ ảnh/video.
- Một sự kiện `eyes_closed` tại c1 (468–479) vẫn `pending` do bị cắt bởi biên clip.
- Media là tổng hợp (và 3 ảnh LaPa), không đại diện cho điều kiện NIR/thực tế; kết quả không phải tuyên bố sản phẩm hay Euro NCAP.
