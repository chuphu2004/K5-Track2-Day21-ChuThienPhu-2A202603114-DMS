# Báo cáo gán nhãn và kiểm tra chất lượng · g01

**Bản nháp.** Các ô trong ngoặc vuông cần bằng chứng từ CVAT và kết quả từ ZIP của nhóm.

Nhóm xử lý ba clip tổng hợp `g01-c1`, `g01-c2`, `g01-c3` (480 frame mỗi clip, 30 fps) và 12 ảnh landmark. P2 gán độc lập video `c1` và ba ảnh tổng hợp chung trong `c1-r2` để đo đồng thuận.

## Kết quả phần P2 trước khi gom bài

| Bộ nhãn | Frame state | Điểm landmark | Khung mặt | Kết quả kiểm tự động |
|---|---:|---:|---:|---|
| `c2` lượt `before` | 480 | 200 | 4 | 0 blocker, 0 error, 0 cờ review |
| `c1-r2` lượt `overlap` | 480 | 150 | 3 | 0 blocker, 0 error, 1 cờ review `EVENT_DURATION` |

Ở `c1-r2`, đoạn nhắm mắt 468–479 chạm cuối clip. Đoạn quan sát được dài 12 frame và được đánh dấu `partial_event`. Trên ảnh LaPa của `c2`, hai mắt bị kính râm che, nên 16 điểm mắt được đặt `outside` với lý do `sunglasses`.

Các số trên lấy từ hai lượt kiểm riêng của P2. Số liệu before/after của cả nhóm và kết quả đồng thuận sẽ được bổ sung sau khi gom export của P1.

## Ca khó và quyết định review

| Clip, frame hoặc ảnh | Bằng chứng quan sát | Quyết định và cách xử lý |
|---|---|---|
| [Ca state hoặc biên event] | [Khoảng frame, trạng thái quan sát, issue ID] | [Giữ hoặc sửa nhãn, giải thích theo guideline] |
| [Ca landmark] | [Ảnh, cụm/ID điểm, lý do nhìn thấy hoặc bị che] | [Trạng thái điểm và lý do] |
| [Ca cần xem lại] | [Clip/frame hoặc tên ảnh, issue ID] | [Quyết định và bằng chứng sau khi kiểm tra] |

## Kết quả trước và sau khi sửa

| Chỉ số | Before | After |
|---|---|---|
| Số flag theo mức blocker / error / review | [từ `summary.json`] | [từ `summary.json`] |
| Frame state lỗi đã xác nhận / frame đã kiểm | [n/N] | [n/N] |
| Điểm landmark lỗi đã xác nhận / điểm đã kiểm | [n/N] | [n/N] |
| Event lỗi đã xác nhận / event đã kiểm | [n/N] | [n/N] |

Quyết định QC [Release / Hold / Rework]. Lý do [ghi theo `qc_summary.json` và ca chưa phân xử, nếu có].

## Đồng thuận và phân xử `c1`

- Từ `qc/agreement.json` điền số frame được so, tỉ lệ frame bất đồng, F1 event, số điểm landmark được so và NME nếu có.
- Ghi ca hai người bất đồng, nhãn ban đầu của mỗi người, bằng chứng đã xem và quyết định cuối. Giữ nguyên bản gán độc lập đã xuất.
- Phạm vi đồng thuận gồm video `c1` và ba anchor tổng hợp. Kết quả QC áp dụng cho mẫu đã kiểm. [Ghi thêm hạn chế thực tế của nhóm].
