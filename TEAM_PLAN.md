# Kế hoạch Day 21 DMS: nhóm 2 người

Đề viết cho nhóm 4–6 người với 4 suất gán nhãn: c1, c2, c3 và c1-r2. Nhóm 2 người thì **mỗi người gán 2 suất**.
Ràng buộc duy nhất: người gán c1 gốc **không** được gán c1-r2.

| | **P1: Phú** (nhóm trưởng, Data engineer) | **P2: bạn còn lại** (Reviewer, Report) |
|---|---|---|
| Gán nhãn | `c1` (video + 4 ảnh) và `c3` (video + 4 ảnh) | `c2` (video + 4 ảnh) và `c1 --replica 2` (video + 3 ảnh tổng hợp), làm **độc lập**, không xem bản c1 của P1 |
| Tạo task | `create-tasks --clips c1 --apply`, rồi `--clips c3 --apply` | `create-tasks --clips c2 --apply`, rồi `--clips c1 --replica 2 --apply` |
| Vai sau khi gán | Gom ZIP, làm sạch `<owner>/<assignee>`, chạy `normalize`, `check`, `compare` và `qc`; gom `submission/`; tạo tag và nộp LMS | Review flag (`qc/review_log.csv`), viết YAML QC và phiếu `qc_form.csv`, `report.md`, `submission/README.md` |
| Review chéo | Xem flag của c2 | Xem flag của c1 và c3 |
| Phân xử c1 vs c1-r2 | Hai người cùng xem từng điểm bất đồng và ghi lý do vào report. P2 ghi biên bản. | |

Khối lượng: P1 có 2 video và 8 ảnh, P2 có 2 video và 7 ảnh. Mỗi người gán khoảng 2 giờ, nên bắt đầu gán sớm.

## Trước buổi lab (mỗi người, trên máy mình)

1. Cài Git, Python ≥ 3.10, Docker Compose, **FFmpeg** (`sudo apt install ffmpeg` hoặc bản tải về, kiểm `ffprobe -version`).
2. Chạy CVAT 2.75.x ở `http://localhost:8080`. Vào **Settings → Security** để tạo PAT có quyền ghi.
3. P1 fork xong thì mời P2 làm collaborator. P2 clone fork, rồi chạy `git config user.name` và `user.email` (email noreply).
4. `python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && cp .env.example .env`, dán token vào `CVAT_TOKEN`.
5. `python -m dms_lab preflight --cvat on` → `0 FAIL` + `[PASS] CVAT auth`.
6. Luyện đọc flag trên fixture (10 phút):
   ```bash
   python -m dms_lab normalize --input fixtures/public/corrupt --manifest fixtures/public/manifest --out work/fx
   python -m dms_lab check --input work/fx --out reports/fx   # so với bảng C1–C7 trong fixtures/README.md
   ```
7. Đọc kỹ STUDENT_LAB §4 (guideline). Điểm hay mất: event `true` ở start, `false` ở **end+1**; `eyes_closed` ≥ **16** frame,
   `yawn` và `phone` ≥ **30** frame; `unknown` hoặc `occluded` phải có `review_reason`; landmark không được xóa điểm, điểm
   không thấy dùng `outside` + `visibility_reason`; face box và 7 cụm **cùng một group**.

## Lịch làm (3 giờ, theo CHECKPOINTS.md)

| Mốc | P1 | P2 |
|---|---|---|
| 0:00–0:15 | Giải nén gói `day21-gXX-package.zip`, chạy `prepare`, `preflight`, `create-tasks` c1 và c3 (dry-run, rồi `--apply`); thử E1–E4 | Như P1 với c2 và c1-r2 |
| 0:15–1:15 | Gán **c1** (video trước, rồi 4 ảnh) | Gán **c1-r2** trước (để bản độc lập xong sớm), rồi bắt đầu c2 |
| 1:15–1:50 | Gán **c3** | Gán xong **c2** |
| 1:50–2:05 | Mỗi người `export --out exports/before`, làm sạch ZIP rồi gửi P1. P1 gom 6 ZIP, chạy `normalize` và `check` vào `reports/before` (không còn NOTE "not in these exports") | P2 gửi 2 ZIP before (c2). Giữ ZIP r2 riêng. |
| 2:05–2:25 | Sửa flag của c1 và c3 trên CVAT, export ra `exports/after`; gom 6 ZIP after, chạy `normalize` và `check` vào `reports/after` | Chép `issues.csv` sang `qc/review_log.csv`, điền ≥ 3 flag (`status`, `decision`, `evidence_ref`) **trước khi sửa**; sửa c2 và export after |
| 2:25–2:40 | Nhận 2 ZIP `-r2`, chạy `normalize` vào `work/overlap`, rồi `compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json` | Cùng P1 phân xử c1; viết `qc/qc_input_before.yaml` và `qc/qc_input_after.yaml` (mẫu số **riêng từng tầng**); chạy `qc` và `qc --form-template`, rồi điền phiếu |
| 2:40–3:00 | Gom `submission/` (lệnh ở SUBMISSION.md), `git diff --cached --name-only`, commit, push, tag `day21-submission`, nộp LMS | `report.md` (ca khó, số trước/sau, phân xử, hạn chế) + `submission/README.md` (lệnh chạy lại, phiên bản CVAT/dms_lab/guideline, bảng đóng góp) |

## Lưu ý

- **Bảng đóng góp** chỉ được 2 điểm khi có ≥ 3 thành viên. Nhóm 2 người nên hỏi Coach trước, và vẫn điền đủ 2 dòng.
- Không commit ảnh, video, `.env`, gói đề hay `data/` (đã có trong `.gitignore`). Trước khi commit, kiểm cả nội dung **bên trong ZIP**.
- Link "open job/frame" trong report gộp chỉ mở đúng task trên máy P1. Với flag của c2, P2 mở bằng `clip_id` + frame trên CVAT của mình.
- Ảnh thật LaPa: tự gán, không tra nhãn gốc. Chỉ gán đúng mặt ghi trong `data/README_day21-gXX.md`.
- Bonus (+20) chỉ làm nếu còn thời gian. Hướng dễ nhất là **B (Temporal)** hoặc **C (EAR)** qua `dms_lab/student_extensions/`.
