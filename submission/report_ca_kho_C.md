# Ca khó: clip c3 và bản độc lập c1-r2 (thành viên C)

Phần này để ghép vào `report.md`. Nguồn số liệu: keyframe đã lưu trên CVAT, `events.csv` và `issues.csv` sinh bằng
`normalize`/`check` từ ZIP annotations-only (đã xoá owner/email). Guideline `dms-lab-v1.1`, CVAT 2.81.0.

## 1. Video c3 (kịch bản che khuất), 480 frame

| Đoạn (frame) | Hiện tượng | Nhãn | Lý do |
|---|---|---|---|
| 15–29 | hai mắt nhắm, n = 15 | `eye=closed`, `eyes_closed_event=false` | ngưỡng là ≥ 16 frame; 15 frame = 0,5 s chưa đủ (frame 14 và 30–32 chỉ `half`) |
| 70–99, 349–381 | khẩu trang | `mouth=occluded`, `yawn_event=unknown`, `review_reason=occlusion` | không quan sát được miệng thì không kết luận có/không ngáp |
| 127–135 | ảnh mờ | giữ state nhìn thấy được, `review_reason=blur` | vẫn phân biệt được mắt mở, miệng khép |
| 164–177 | tay che mắt trái (theo ảnh) | `eye_left=occluded`, `eye=occluded`, `eyes_closed_event=unknown` | một mắt occluded → `eye=occluded` |
| 217–246 | kính râm | `eye_*=occluded`, `eyes_closed_event=unknown` | không thấy mắt; `gaze` giữ `road` theo hướng mặt (ca phải tự quyết) |
| 282–311 | ngáp, n = 30 | `yawn_event=true` tại 282, `false` tại 312 | vừa đúng ngưỡng ≥ 30 frame |

Kết quả công cụ: 1 event (`yawn` 282–311, confirmed). `check`: 0 blocker, 0 error, 1 review.

## 2. Video c1-r2 (kịch bản mệt mỏi, gán độc lập)

| Đoạn (frame) | Hiện tượng | Nhãn | Lý do |
|---|---|---|---|
| 18–33, 278–293 | nhắm, n = 16 | `eyes_closed_event=true` | vừa đúng ngưỡng; frame lim dim trước/sau không cộng vào |
| 193–195 | chớp mắt, n = 3 | `eye=closed`, event `false` | state đúng từng frame, event cần ≥ 16 |
| 230–248 | lim dim | `eye=half`, không event | `half` không phải bằng chứng cho `eyes_closed` |
| 140–147 | nháy mắt trái | `eye_left=closed`, `eye_right=open`, `eye=unknown`, `review_reason=asymmetric` | quy tắc tổng hợp closed + open |
| 71–109 | miệng mở/khép liên tục, độ mở nhỏ | `mouth=talk` | xem cả đoạn: không phải ngáp |
| 331–359 | ngáp, n = 29 | `mouth=yawn`, `yawn_event=false` | thiếu 1 frame so với ngưỡng 30 |
| 468–479 | nhắm chạm frame cuối, n = 12 | `eyes_closed_event=true`, `review_reason=partial_event` | công cụ ghi `pending`, không tính positive |

## 3. Landmark

| Ảnh | Ca | Quyết định |
|---|---|---|
| `g01-c3_f00095` | khẩu trang | môi 30–49 `outside` + `mask`; mũi 12–13 `occluded` (còn ước lượng được) |
| `g01-c3_f00170` | tay che mắt trái | `mattrai` 14–21 `occluded` + `hand` (guideline 4.3 lấy đúng ví dụ này) |
| `g01-c3_f00217` | kính râm | `mattrai`, `matphai` `outside` + `sunglasses`: mất căn cứ, không phải ước lượng |
| `g01-c3r` (LaPa) | biểu cảm mạnh, há miệng | viền môi trong tách xa viền ngoài; chỉ gán mặt quanh (343, 394) |
| `g01-c1_f00024`, `f00292` | mắt nhắm | mi trên trùng mi dưới, vẫn `visible` |
| `g01-c1_f00143` | nháy mắt | mắt trái mi trùng nhau, mắt phải mở |

## 4. Flag và quyết định review

| Flag | Vị trí | Đề xuất | Bằng chứng |
|---|---|---|---|
| `VISIBILITY_MIN` | c3, `f00170`, `mattrai` (0 visible < 4) | `false_positive` | tay che nhưng hình mắt còn suy ra được → `occluded` + `hand` |
| `EVENT_DURATION` | c1-r2, 468–479 | `false_positive` | đoạn bị cắt ở biên clip, đã đặt `partial_event` → `pending` |

Đồng thuận c1 giữa người gán gốc và bản độc lập (Nam đo bằng `compare --intersect`): state 100 %, event F1 = 1.0,
landmark 146/150 điểm khớp.

## 5. Lỗi tự bắt khi rà lại trước khi export

- Đặt `eyes_closed_event=true` cho đoạn nhắm 15 frame (c3) và `yawn_event=true` cho đoạn ngáp 29 frame (c1-r2) → sửa thành `false`.
- Sửa thuộc tính ở một keyframe, CVAT lan giá trị sang các keyframe sau (`eyes_closed_event=unknown` lan từ 164 đến hết clip;
  `review_reason=occlusion` còn ở frame 247 sau khi tháo kính) → phải kiểm lại từng keyframe sau mỗi lần sửa.
- Gõ sai `driver_id` (`driver_01`) và `face_uid` (thừa ký tự) → sửa theo `clips.csv`.
- Ban đầu để mắt sau kính râm là `occluded` → đổi sang `outside` theo guideline 4.3.

## 6. Hạn chế

- Các ca sát ngưỡng (15/16, 29/30, 30/30 frame) phụ thuộc hoàn toàn vào việc chọn frame biên; lệch 1 frame đổi kết quả event.
- Ranh giới `half`/`closed` (mí che 80 %) và `talk`/`other_open`/`yawn` là đánh giá bằng mắt, chưa có số đo.
- `gaze` khi đeo kính râm chỉ suy từ hướng mặt; nhóm chọn `road` và áp dụng nhất quán.
- Ảnh LaPa không có trạng thái điểm trong nhãn gốc; vị trí điểm chưa được so với gold trước khi nộp.
- CVAT 2.81.0 mới hơn bản đã kiểm (2.75); không thấy khác biệt trong export, nhưng chưa kiểm toàn diện.
