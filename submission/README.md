# Day 21 · DMS: bài nộp nhóm g01

Lớp/nhóm: K5 · Track 2 · Day 21 · gói đề `day21-g01`. Báo cáo chi tiết nằm ở [report.md](report.md).

## Phiên bản

| Thành phần | Phiên bản |
|---|---|
| CVAT | Community 2.82.0 (chạy cục bộ trên máy mỗi thành viên; toolkit đã kiểm trên 2.75, preflight báo WARN version) |
| Toolkit | `dms_lab` 1.1.0 |
| Guideline | `dms-lab-v1.1` (schema `config/taxonomy.v1.1.yaml`, 50 điểm / 7 cụm theo Bài 3) |
| Python / FFmpeg | Python 3.10.12, FFmpeg 4.4.2 (Ubuntu 22.04) |

## Lệnh chạy lại

Chạy từ gốc repo, sau khi giải nén `day21-g01-package.zip` và điền `.env` (`CVAT_HOST`, `CVAT_TOKEN`).

```bash
# 0. Chuẩn bị và kiểm môi trường
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# 1. Tạo task trên CVAT của từng người (dry-run trước, rồi --apply)
python -m dms_lab create-tasks --clips c1 --apply              # Chu Thiên Phú
python -m dms_lab create-tasks --clips c3 --apply              # Chu Thiên Phú
python -m dms_lab create-tasks --clips c2 --apply              # Nguyễn Việt Anh
python -m dms_lab create-tasks --clips c1 --replica 2 --apply  # Nguyễn Việt Anh, gán độc lập

# 2. Lượt 1: export annotations-only, xoá <owner>/<assignee> trong ZIP, gom 6 ZIP rồi kiểm
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# 3. Review flag (qc/review_log.csv), sửa trên CVAT, export lại vào thư mục mới
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# 4. Đồng thuận trên c1 (bản -r2 của người gán độc lập)
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# 5. Quyết định QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

`normalized/` là đầu ra của `normalize` chạy từ `exports/after/`. `qc/before/` và `qc/after/` là đầu ra của `check`.

## Bảng đóng góp

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| Chu Thiên Phú (2A202603114) | Annotator c1, c3 · Data engineer · Reviewer · Report | Gán c1 và c3 (state + landmark); sửa 15 lỗi c1; gom và làm sạch ZIP; chạy normalize/check/compare/qc; review 17 flag và review chéo c2; phân xử c1 vs c1-r2; phiếu QC; report và README |
| Nguyễn Việt Anh (2A202603095) | Annotator c2, c1-r2 độc lập | Gán c2 (state + landmark); gán độc lập c1-r2 (video + 3 ảnh tổng hợp) |

Nhóm 2 người: mỗi người gán 2 phần; người gán c1-r2 khác người gán c1 để giữ độc lập.
