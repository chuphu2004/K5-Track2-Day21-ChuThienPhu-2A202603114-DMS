# Day 21 DMS · Nhóm g01

**Bản nháp.** Điền mã thành viên chính thức và đối chiếu lệnh với lượt chạy cuối trước khi nộp.

- Gói dữ liệu `day21-g01-package`, toolkit `dms_lab 1.1.0`, guideline `dms-lab-v1.1`.
- CVAT Community của P2: `2.84.0`. CVAT của P1: [điền phiên bản đã chạy].

## Đóng góp theo kế hoạch

| Thành viên | Đóng góp |
|---|---|
| P1 · Phú [mã thành viên] | Gán `g01-c1` và `g01-c3`, rà chéo `c2`, gom và kiểm ZIP, chạy pipeline, cùng phân xử overlap, chốt bài nộp. |
| P2 · [mã thành viên] | Gán `g01-c2` và gán độc lập `g01-c1-r2`, rà chéo `c1` và `c3`, ghi quyết định review và biên bản phân xử, lập phiếu QC và viết báo cáo. |

## Chạy lại từ các ZIP trong bài nộp

Chạy từ gốc repo sau khi cài `requirements.txt`. Lệnh dưới đây dùng shell Bash và ghi các kết quả chạy lại vào `work/reproduce/`.

```bash
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/before --out work/reproduce/before
python -m dms_lab check --input work/reproduce/before --out work/reproduce/qc-before
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/after --out work/reproduce/after
python -m dms_lab check --input work/reproduce/after --out work/reproduce/qc-after
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/overlap --out work/reproduce/overlap
python -m dms_lab compare --ref work/reproduce/after --pred work/reproduce/overlap --intersect --out work/reproduce/agreement.json
```

Lệnh `check` có thể trả mã `2` khi còn blocker và vẫn ghi báo cáo. Kết quả cần đối chiếu với `submission/qc/`.

Khi có hai tệp YAML đã điền từ lượt review, tạo lại quyết định QC bằng lệnh sau.

```bash
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out work/reproduce/qc_summary.json
```
