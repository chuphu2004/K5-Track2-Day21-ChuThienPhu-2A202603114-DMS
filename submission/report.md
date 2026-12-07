# Báo cáo Day 21 · DMS: nhóm g01

> Số liệu tính trên đủ 6 ZIP (3 video × 480 frame = 1440 frame, 12 ảnh landmark = 600 điểm) và 2 ZIP overlap c1-r2.
> c2 còn 2 lỗi đã xác nhận nhưng chưa sửa (mục 4.2), được tính vào tầng state sau sửa.

## 1. Phạm vi và dữ liệu

| Clip | Kịch bản | Nội dung chính |
|---|---|---|
| g01-c1 | fatigue | chớp mắt, nhắm mắt kéo dài, nhắm một mắt, nói chuyện, ngáp, nhắm mắt chạm cuối clip |
| g01-c2 | distraction (ảnh xám) | cúi nhìn đùi, quay đầu ra sau (mất mặt), liếc sang bên, cúi đầu cạnh điện thoại, chớp mắt, liếc xuống |
| g01-c3 | occlusion | khẩu trang (2 đoạn), ảnh mờ, tay che mắt, kính râm, ngáp |
| g01-c1r / c2r / c3r | ảnh thật LaPa | mặt nghiêng / bị che / há miệng cười |

Quyền dữ liệu: video và 9 ảnh tổng hợp (`CC0-synthetic`, `perm-synth-0001`); 3 ảnh LaPa theo giấy phép giảng dạy phi
thương mại (`lapa-licence-teaching`). Bài nộp không chứa ảnh hay video. ZIP đã xoá `<owner>`/`<assignee>`.

## 2. Ca khó và cách xử lý

| Ca | Clip / frame | Quyết định | Căn cứ guideline |
|---|---|---|---|
| Nhắm mắt đúng 15 frame | c3 15–29 | `eye=closed`, `eyes_closed_event=false` | > 0,5 s cần ≥ 16 frame |
| Nhắm mắt 16 frame | c1 18–33, 278–293 | event `true` tại start, `false` tại end+1 (34, 294) | 16 frame đủ ngưỡng; frame `half` ở hai đầu không tính |
| Ngáp 29 frame | c1 331–359 | `mouth=yawn`, `yawn_event=false` | yawn cần ≥ 30 frame |
| Ngáp 30 frame | c3 282–311 | `yawn_event=true`, `false` tại 312 | đúng ngưỡng 30 frame |
| Nhắm một mắt | c1 140–147 | `eye=unknown` + `review_reason=asymmetric`, event `false` | closed + open → unknown |
| Nhắm mắt chạm cuối clip | c1 468–479 (12 frame) | event `true` + `partial_event` → công cụ ghi `pending` | đoạn chạm biên ngắn hơn ngưỡng |
| Khẩu trang | c3 70–99, 349–381 | `mouth=occluded`, `yawn_event=unknown`; landmark môi và mũi dưới `outside` + `mask` | không thấy bằng chứng → unknown, không phải false |
| Tay che mắt trái | c3 164–177; ảnh f170 | `eye=occluded`, `eyes_closed_event=unknown`; cụm `mattrai` `occluded` + `hand`, vẫn đặt vị trí ước lượng | còn căn cứ hình mắt → occluded |
| Kính râm | c3 217–246; ảnh f217 | hai mắt `occluded`, `gaze=unknown`; landmark mắt `outside` + `sunglasses`, điểm 10 `occluded` | mắt sau kính râm mất căn cứ |
| Ảnh mờ | c3 127–135 | giữ trạng thái quan sát được, thêm `review_reason=blur` | ca cần xem lại |
| Quay đầu ra sau | c2 118–125 | track `outside`, mọi trường unknown | không kéo nhãn qua đoạn mất mặt |
| Cúi nhìn đùi | c2 55–79 | `head=down`, `gaze=other` | cúi nhìn đùi là other, không phải phone |
| Liếc sang bên | c2 162–180, 211–228 | `head=right`, `gaze=unknown` + `ambiguous_target` | không phân biệt được gương hay cửa sổ |
| Mặt nghiêng (LaPa) | c1r | mắt và lông mày bên khuất `outside` + `pose` | điểm khuất vẫn phải có, kèm lý do |

## 3. Số liệu trước / sau

Cùng manifest, cùng luật `check`, cùng 6 ZIP (c2 không có flag nên ZIP after của c2 giống before).

| Chỉ số | Before | After |
|---|---:|---:|
| Tổng flag | 17 | 2 |
| error / review / blocker | 15 / 2 / 0 | 0 / 2 / 0 |
| Event trong `events.csv` | 7 | 4 |
| Event confirmed / pending | 3 / 1 | 3 / 1 |
| Frame state có nhãn thay đổi khi sửa (không tính `driver_id`) | — | 66 / 1440 (4,6 %), toàn bộ ở c1 |
| Ảnh landmark bị lỗi group | 3 / 12 | 0 / 12 |

Chi tiết các trường đổi giữa before và after: `yawn_event` 29 frame, `eyes_closed_event` 25, `review_reason` và
`can_review` 20, `eye` 8; `driver_id` điền cho cả 480 frame của c1. Tọa độ landmark không đổi (sửa group,
`face_uid` của ảnh LaPa c1r và `visibility_reason`).

2 flag còn lại đều là `review` và đã được xem: `EVENT_DURATION` c1 468–479 (đúng quy tắc đoạn chạm biên, `pending`),
`VISIBILITY_MIN` c3 f170 (mắt bị tay che thật, `false_positive`). Ít flag hơn không chứng minh nhãn đúng hơn; checker
chỉ báo vi phạm quy tắc, không đo accuracy.

### Quyết định QC

| Tầng | Mẫu số | Lỗi xác nhận before | after |
|---|---:|---:|---:|
| Tầng | Mẫu số before / after | Lỗi xác nhận before | Tỉ lệ | after | Tỉ lệ |
|---|---:|---:|---:|---:|---:|
| A_state_frames | 1440 / 1440 | 66 | 4,6 % | 53 | 3,7 % |
| A_landmark_points | 600 / 600 | 150 | 25 % | 0 | 0 % |
| B_events | 7 / 4 | 6 | 86 % | 0 | 0 % |

Cách đếm: tầng state đếm frame có ít nhất một trường sai; tầng landmark đếm 150 điểm của 3 mặt không có group (không gắn
được điểm vào face); tầng event đếm từng event của lượt 1 (2 sai biên, 3 thừa, 1 thiếu `partial_event`). Ba mẫu số
không cộng với nhau.

- **Before: Rework (batch).** Tầng landmark và event vượt 10 %.
- **After: Release.** Mọi tầng ≤ 5 %: state 3,7 % (53 frame c2 sai, chưa sửa), landmark 0 %, event 0 %; review
  xong cả 3 clip, không còn lỗi nghiêm trọng chưa phân xử. Release chỉ đúng trên mẫu đã kiểm; 53 frame c2 nên sửa ở
  vòng sau, và nếu một lỗi state nữa xuất hiện thì tầng state sát ngưỡng 5 %.

## 4. Đồng thuận và phân xử (c1 vs c1-r2)

### 4.1 Đồng thuận c1 (bản chính sau sửa vs c1-r2 gán độc lập)

`compare --intersect`, phần chung: video c1 (480 frame) và 3 ảnh tổng hợp (150 điểm). Đây là mức **đồng thuận**, không phải accuracy.

| Tầng | Kết quả |
|---|---|
| State | `eye_left`, `eye_right`, `eye`, `mouth`, `head`, `gaze`, `yawn_event`, `phone_event`: agreement 1,00; `eyes_closed_event`: 0,983 (κ = 0,91) |
| Event | TP 2, FP 0, FN 0, F1 1,00; biên eyes_closed 18–33 và 278–293 lệch 0 frame; mỗi bản 1 event pending (468–479) bị loại khỏi so sánh |
| Landmark | 150/150 điểm trong dung sai, 0 lỗi trạng thái, NME 0,008 |

Bất đồng duy nhất: c1 frame 140–147 (8 frame, một mắt nhắm), bản chính `eyes_closed_event=false`, c1-r2 `unknown`.
**Phân xử: giữ `false`.** Cả hai mắt đều quan sát được, nên có bằng chứng là không phải hai mắt cùng nhắm; đoạn cũng
chỉ 8 frame, dưới ngưỡng 16. `unknown` dành cho trường hợp không quan sát được (che, kính râm).

Lưu ý: c1-r2 được gán độc lập với **bản c1 lượt 1** (có 15 lỗi); đồng thuận cao ở đây là so với bản đã sửa, nên lỗi
lượt 1 của c1 là lỗi của một người gán, người thứ hai không mắc.

### 4.2 Review chéo c2: 2 lỗi xác nhận, chưa sửa

`check` không báo flag nào ở c2. Đối chiếu với video thấy 2 lỗi; người gán c2 chưa sửa trước hạn nên ghi `confirmed`:

| Frame | Nhãn hiện tại | Quan sát | Nhãn đúng |
|---|---|---|---|
| 267–295 (29 frame) | `head=down`, `gaze=unknown` + `ambiguous_target`, `phone_event=unknown` | điện thoại hiện ở góc dưới trái, đầu cúi | `gaze=phone`, `phone_event=false` (29 < 30 frame) |
| 376–399 | `eye=half`, `gaze=unknown` + `ambiguous_target` | mí mắt giống frame 0, chỉ con ngươi nhìn xuống | `eye=open`, `gaze=cluster` (liếc đồng hồ) |

## 5. Hạn chế

- **Dữ liệu tổng hợp:** mặt hoạt hình, không chuyển động đầu, biên trạng thái rõ tới từng frame. Số liệu ở đây không
  đại diện cho video thật hay camera NIR, nơi biên mờ dần và nhãn `half` khó quyết hơn nhiều.
- **Checker chỉ bắt lỗi cấu trúc và quy tắc:** `check` không phát hiện `face_uid` sai của ảnh LaPa c1r (ghi `g01-c1-drv`
  thay vì `g01-c1r-drv`), cũng không biết vị trí điểm có đúng không. Lỗi kiểu này chỉ thấy khi người review đọc lại.
- **Ngưỡng event rất nhạy:** lệch một frame đổi kết quả (15 vs 16, 29 vs 30). Một lỗi gán ở biên là đổi luôn TP/FN.
- **Đoạn chạm biên** (c1 468–479) để `pending`: không rõ sự kiện kéo dài bao lâu sau khi clip kết thúc.
- **Checker không thấy lỗi ngữ nghĩa:** c2 qua `check` với 0 flag nhưng vẫn có chỗ đáng ngờ (mục 4.2); bộ luật chỉ
  kiểm tính nhất quán, không kiểm nhãn có khớp hình hay không.
- **Ảnh thật LaPa:** lông mày bị tóc và gọng kính che, mặt nghiêng làm mất nửa mặt. Điểm `outside` bị chấm sai vị trí
  dù đúng guideline về trạng thái; cân nhắc giữa `outside` và `occluded` với vị trí ước lượng là đánh đổi chưa giải quyết.
- **Ước lượng `half`:** ngưỡng 20 % / 80 % độ che mí ước lượng bằng mắt, không đo.
- **CVAT 2.82** khác phiên bản đã kiểm của toolkit (2.75); export/normalize chạy đúng trên dữ liệu của nhóm nhưng chưa
  kiểm mọi trường hợp.
