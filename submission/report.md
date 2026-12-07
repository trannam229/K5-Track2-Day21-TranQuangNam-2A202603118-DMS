# Báo cáo Day 21 · DMS · Nhóm g01

Guideline `dms-lab-v1.1`, toolkit `dms_lab 1.1.0`, CVAT 2.84.0 (mỗi thành viên chạy CVAT trên máy mình).
Dữ liệu: gói `day21-g01` gồm 3 clip tổng hợp 16 s, 30 fps (c1 fatigue, c2 distraction, c3 occlusion), 9 ảnh landmark tổng hợp và 3 ảnh LaPa.

## 1. Kết luận

**Release** cho mẫu đã kiểm (cả lượt 1 lẫn sau sửa). Mọi tầng ≤ 5 %: lượt 1 có 25/1440 frame state sai (1,74 %), 9/600 điểm
landmark lệch (1,5 %), 0/9 đoạn event sai; sau sửa cả ba tầng về 0. Không còn lỗi nghiêm trọng chưa phân xử; hai mục
`unresolved` là câu hỏi quy ước, không đổi event. Quyết định chỉ áp dụng cho mẫu đã kiểm, không phải tuyên bố về sản phẩm.

## 2. Ca khó và cách gán

### c1 · fatigue (A gán, C gán độc lập)

Trạng thái mắt và miệng được đo trên từng frame (độ mở mi tính bằng số pixel giữa mi trên và mi dưới, mắt mở = 17 px), rồi
đối chiếu với ngưỡng của guideline: open khi mi che < 20 %, half khi 20–80 %, closed khi ≥ 80 %. Các biên dưới đây đã đếm
từng frame trên ảnh phóng to.

| Frame | Quan sát | Nhãn | Lý do |
|---|---|---|---|
| 18–33 | hai mắt nhắm 16 frame | `eyes_closed_event=true` (18), `false` (34) | 16 frame > 0,5 s; frame 16–17 và 34–35 là half, không tính vào đoạn closed |
| 140–147 | chỉ mắt trái (theo ảnh) nhắm | `eye_left=closed`, `eye_right=open`, `eye=unknown`, `review_reason=asymmetric`, event `unknown` | quy tắc tổng hợp §4.1: closed + open → unknown; không có bằng chứng `eye=closed` nên event không thể true/false |
| 193–195 | chớp mắt 3 frame | state `closed`, event `false` | ngắn hơn ngưỡng 16 frame |
| 230–248 | mắt lim dim | `eye=half` | mi che khoảng 50 % |
| 278–293 | hai mắt nhắm 16 frame | event `true` | như đoạn 18–33 |
| 331–359 | ngáp 29 frame | `mouth=yawn`, `yawn_event=false` | 29 frame < 30 frame (1 s); ca bẫy ngưỡng 29/30 |
| 468–479 | nhắm mắt tới hết clip, 12 frame | event `true` + `review_reason=partial_event` | đoạn chạm biên clip, công cụ ghi `pending`, không tính là positive |
| 71–109 | miệng mở/khép theo nhịp | `mouth=talk` | không phải ngáp: biên độ nhỏ, lặp lại |

Đầu (`front`) và hướng nhìn (`road`) không đổi trong cả clip: khung mặt đứng yên, mống mắt luôn ở giữa mắt.

Landmark c1: 3 ảnh tổng hợp (f00024 hai mắt nhắm, f00143 nháy một mắt, f00292 hai mắt nhắm). Với mắt nhắm, mi trên và mi dưới
trùng nhau trên đường mi, đúng §4.3. Ảnh LaPa c1r (mặt quay nghiêng mạnh): điểm được đặt sơ bộ bằng MediaPipe Face Mesh chạy
cục bộ (ảnh không rời máy, theo giấy phép LaPa), rồi chỉnh trên CVAT 19 điểm ở lông mày gần, môi ngoài và mũi. Cụm lông mày
xa và mắt xa bị sống mũi che: giữ `occluded` + `visibility_reason=pose` với vị trí ước lượng, sắp lại thứ tự 22 (góc trong) →
26 (góc ngoài) và 5 → 9 (trong → ngoài).

### c2 · distraction (B gán)

Đầu và mắt luôn thấy rõ, trừ đoạn 118–125. Khó ở c2 là phân biệt hướng nhìn (`gaze`) và đếm đúng độ dài đoạn nhìn
điện thoại. Các biên dưới đây đếm từng frame, frame đầu và frame cuối đều mang trạng thái đó.

| Frame | Quan sát | Nhãn | Lý do |
|---|---|---|---|
| 24 trở đi | điện thoại xuất hiện trong khung nhưng mắt vẫn nhìn đường | `gaze=road` | có điện thoại trong hình chưa đủ; `phone` chỉ khi rõ đang nhìn vào nó |
| 55–79 | cúi đầu, mống mắt nhìn xuống đùi, không có điện thoại | `head=down`, `gaze=other` | §4.1: cúi nhìn đùi là `other`. Lượt 1 ghi `road`, reviewer bắt được và đã sửa |
| 118–125 | mặt quay hẳn đi, chỉ thấy phía sau đầu | mọi trường mắt/miệng `occluded`, `head`/`gaze` `unknown`, ba event `unknown`, `review_reason=occlusion` | không quan sát được thì không kết luận; mặt vẫn trong khung nên không bấm Outside (quy ước còn chờ chốt, xem §6) |
| 162–180, 211–228 | quay đầu sang phải (theo ảnh), mắt nhìn theo hướng đầu | `head=right`, `gaze=side` | 19 và 18 frame; hướng nhìn theo mống mắt, không phải gương hay bảng đồng hồ |
| 267–295 | cúi nhìn điện thoại 29 frame | `head=down`, `gaze=phone`, `phone_event=false` | 29 frame < 30 frame (1 s). Ca bẫy ngưỡng 29/30: frame 266 và 296 đã nhìn đường |
| 331–340 | chớp mắt: half 331–333, closed 334–337, half 338–340 | `eye` theo từng frame, `eyes_closed_event=false` | 4 frame closed, xa dưới ngưỡng 16 frame |

Landmark c2: f00057 (cúi đầu), f00179 (quay phải), f00274 (nhìn điện thoại) đủ 50 điểm `visible`. Ở f00179 điểm 10 lượt 1
nằm cao hơn đỉnh sống mũi 6,5 px; đã đặt lại 10 ở đỉnh sống mũi và chia đều 11–12. Ảnh LaPa c2r (đeo kính râm, chỉ gán mặt
quanh (262, 302)): hai cụm mắt, hai cụm lông mày và điểm 10 để `outside` + `sunglasses` (27 điểm); mũi còn lại và môi `visible`.

### c3 · occlusion (C gán)

Tài xế đeo kính cận trong suốt suốt clip: vẫn thấy mắt nên không tính là che. Các biên dưới đây đếm từng frame, frame
đầu và frame cuối đều mang trạng thái đó.

| Frame | Quan sát | Nhãn | Lý do |
|---|---|---|---|
| 15–29 | hai mắt nhắm 15 frame | state `closed`, `eyes_closed_event=false` | 15 frame = 0,5 s chưa đủ ngưỡng 16 frame; frame 14 và 30–32 là half, không tính vào đoạn closed. Ca bẫy ngưỡng 15/16 |
| 70–99, 349–381 | khẩu trang che kín miệng và mũi | `mouth=occluded`, `yawn_event=unknown`, `review_reason=occlusion` | không quan sát được miệng thì không kết luận có/không ngáp (§4.2) |
| 127–135 | ảnh mờ | giữ state nhìn thấy được (mắt open, miệng closed), `review_reason=blur` | mờ nhưng vẫn phân biệt được; chỉ dùng `unknown` khi không phân biệt được |
| 164–177 | tay che mắt trái (theo ảnh) | `eye_left=occluded`, `eye=occluded`, `eyes_closed_event=unknown` | một mắt occluded → `eye=occluded` (§4.1) |
| 217–246 | kính râm | `eye_left`, `eye_right`, `eye` = `occluded`, `eyes_closed_event=unknown` | không thấy mắt. `gaze` giữ `road` theo hướng mặt (đầu `front`, không có điện thoại): đây là quyết định của nhóm, không suy từ mống mắt |
| 282–311 | ngáp 30 frame | `mouth=yawn`, `yawn_event=true` (282), `false` (312) | vừa đúng ngưỡng 30 frame; lệch 1 frame ở biên sẽ thành 29 và event phải `false` |

Mỗi đoạn che/mờ đặt `review_reason` và `can_review` ở frame đầu, trả về `none` ở frame ngay sau frame cuối.

Landmark c3: ảnh f00095 (khẩu trang) để 20 điểm môi 30–49 `outside` + `mask`, điểm mũi 12–13 `occluded` vì còn ước lượng
được theo sống mũi; ảnh f00170 (tay che) để `mattrai` 14–21 `occluded` + `hand` (§4.3 lấy đúng ví dụ tay che mắt);
ảnh f00217 (kính râm) để cả hai cụm mắt `outside` + `sunglasses` vì không còn căn cứ ước lượng. Ảnh LaPa c3r (há miệng):
chỉ gán mặt quanh (343, 394), viền môi trong tách xa viền môi ngoài.

Lỗi C tự bắt khi rà lại trước khi gửi ZIP: đặt nhầm event `true` cho đoạn nhắm 15 frame; sửa thuộc tính ở một keyframe làm
CVAT lan giá trị sang mọi keyframe phía sau (`eyes_closed_event=unknown` lan từ frame 164 tới hết clip, `review_reason=occlusion`
còn ở frame 247 sau khi tháo kính), nên sau mỗi lần sửa phải kiểm lại các keyframe phía sau.

## 3. Quy trình kiểm tra

1. Mỗi người gán trên CVAT của mình, export annotations-only, gửi ZIP. Trước khi chuẩn hóa, xoá `<owner>`/`<assignee>`
   (tên tài khoản, email) trong `annotations.xml`; tên task, frame và nhãn giữ nguyên.
2. `normalize` + `check` trên bản gộp lượt 1 (`qc/before/`).
3. Reviewer xem từng flag trên CVAT, sau đó xem lại cả 3 clip ở các biên trạng thái (ảnh phóng to từng frame quanh mỗi biên)
   để tìm lỗi mà luật tự động không bắt được. Ghi quyết định vào `qc/review_log.csv` trước khi sửa.
4. Người sở hữu clip sửa trên CVAT, export vào `exports/after/`; chạy lại `normalize` + `check` (`qc/after/`).
5. `compare --intersect` giữa bản c1 của A (sau sửa) và bản độc lập c1-r2 của C; phân xử bất đồng.
6. `qc` cho quyết định trước/sau theo từng tầng, điền phiếu `qc/qc_form.csv`.

## 4. Số liệu trước / sau

### Flag của `check`

| Lượt | Blocker | Error | Review | Ghi chú |
|---|---:|---:|---:|---|
| Lượt 1 (6 ZIP) | 0 | 0 | 4 | 1 `EVENT_DURATION` (partial event c1), 3 `VISIBILITY_MIN` (2 ở LaPa c1r, 1 ở c3 f00170) |
| Sau sửa (6 ZIP) | 0 | 0 | 4 | cùng 4 flag, nhãn giữ nguyên vì đã kết luận `false_positive` |

Cả 4 flag đều là `false_positive` sau khi xem bằng chứng: nhãn đúng guideline, flag chỉ yêu cầu người xem. Số flag không
đổi sau sửa vì các lỗi thật đều nằm ngoài phạm vi luật tự động (xem bảng lỗi reviewer tìm được).

### Lỗi đã xác nhận theo tầng (mẫu số tách riêng)

| Tầng | Mẫu số | Lỗi lượt 1 | Tỉ lệ | Lỗi sau sửa | Tỉ lệ |
|---|---:|---:|---:|---:|---:|
| State frame (3 clip × 480) | 1440 | 25 (c2, `gaze` 55–79) | 1,74 % | 0 | 0 % |
| Điểm landmark (12 ảnh × 50) | 600 | 9 (c1 điểm 12–13 × 3 ảnh; c2 f00179 điểm 10–12) | 1,50 % | 0 | 0 % |
| Đoạn bằng chứng event | 9 | 0 | 0 % | 0 | 0 % |

Mẫu số event là 9 đoạn bằng chứng liên tục (`eye=closed`, `mouth=yawn`, `gaze=phone`), mỗi đoạn một quyết định:
c1 18–33, 193–195, 278–293, 331–359, 468–479; c2 267–295, 334–337; c3 15–29, 282–311. Quyết định từng tầng:
[qc/qc_summary.json](qc/qc_summary.json), đầu vào: `qc_input_before.yaml`, `qc_input_after.yaml`.

So export lượt 1 và sau sửa: đúng 25 frame state và 9 điểm landmark thay đổi, event không đổi. Không có thay đổi ngoài
các lỗi đã ghi trong `review_log.csv`.

### Lỗi reviewer tìm được ngoài flag

| Mục | Quan sát | Quyết định |
|---|---|---|
| c2 frame 55–79, `gaze` | cúi đầu, mống mắt nhìn xuống đùi, không có điện thoại; nhãn `road` | `confirmed`: sửa thành `other` (§4.1) |
| c2 frame 118–125 | không thấy mặt, chỉ thấy khối tóc phía sau đầu; nhãn mọi trường `occluded` | `unresolved`: guideline chỉ nêu `outside` khi mặt ra khỏi khung hình; giữ nhãn, ghi vào hạn chế |
| c2 frame 267–295, `phone_event` | nhìn điện thoại đúng 29 frame | `false_positive`: dưới ngưỡng 30 frame, event `false` là đúng |
| c2 ảnh f00179, `songmui` | điểm 10 cao hơn đỉnh sống mũi 6,5 px, 11–12 lệch theo | `confirmed`: đặt lại 10 ở đỉnh sống mũi, chia đều 11–12 |
| LaPa c2r, kính râm | 27 điểm `outside` (hai mắt, hai lông mày, điểm 10) | `unresolved`: lông mày và đỉnh sống mũi có thể còn ước lượng được (`occluded`); giữ `outside`, ghi hạn chế |

Lỗi `gaze` c2 và mũi f00179 được sửa trên CVAT của A sau khi nhập export của B, rồi export lại vào `exports/after/`.

## 5. Đồng thuận và phân xử (c1)

Đo bằng `compare --intersect` giữa bản c1 của A và bản c1-r2 của C (theo phân vai, C gán trên CVAT của mình và không xem bản của A trước khi gửi ZIP).

| Tầng | Chỉ số lượt 1 | Sau phân xử |
|---|---|---|
| State | agreement 1,00 và Cohen κ = 1,00 cho mọi trường có từ 2 lớp; 8/480 frame khác nhau (1,67 %) ở `eyes_closed_event` | không đổi: 8 frame 140–147 là chỗ nhóm giữ `unknown` của A |
| Event | 2 TP, 0 FP, 0 FN, F1 = 1,00, biên lệch 0 frame (không tính 1 event `pending` ở cuối clip) | không đổi |
| Landmark | 146/150 điểm trong dung sai, NME 0,0087 | 150/150 trong dung sai, NME 0,0079 |

Bất đồng và cách phân xử:

- **Chóp mũi (điểm 13):** A đặt ở đáy vòng cung mũi (y 288,5), C đặt ở cuối sống mũi (y 281–283), lệch 5–8 px trên cả 3 ảnh,
  vượt dung sai visible 5 px. Nhóm chọn cách của C: chóp mũi là cuối sống mũi, phía trên đường cung cánh mũi (cùng quy ước
  với bộ 68 điểm iBUG). A sửa 3 ảnh trên CVAT, 10–13 chia đều lại.
- **Event frame 140–147 (nháy một mắt):** A `unknown`, C `false`. Giữ `unknown`: `eye=unknown` nên không có bằng chứng
  `eye=closed`, §4.2 yêu cầu `unknown` khi bằng chứng không quan sát được.

Đồng thuận ở đây đo mức giống nhau giữa hai người, không phải độ chính xác so với gold.

## 6. Hạn chế

- Video và 9 ảnh là tổng hợp, màu phẳng, đầu gần như đứng yên: đo pixel cho kết quả rất ổn định, nhưng không đại diện cho
  camera NIR thật, rung xe hay ánh sáng thay đổi. Cách đo này sẽ không dùng được nguyên vẹn trên dữ liệu thật.
- Ảnh LaPa c1r quay nghiêng mạnh: mắt xa và lông mày xa chỉ là vị trí ước lượng, có thể lệch hơn ngưỡng chấm (8 % khoảng cách
  hai khoé mắt ngoài ≈ 5,2 px ở ảnh này). Trạng thái điểm trên ảnh thật không được chấm, nhưng vị trí thì có.
- Ảnh LaPa c2r đeo kính râm: B để 27 điểm `outside`, gồm cả lông mày và đỉnh sống mũi có thể còn ước lượng được. Điểm
  `outside` không chấm vị trí nên không ảnh hưởng điểm số, nhưng quy ước này cần thống nhất trước khi gán số lượng lớn.
- Quy ước cho mặt quay hẳn đi (c2 frame 118–125) chưa rõ trong guideline (`occluded` hay `outside`); nhóm giữ `occluded` và
  đánh dấu cần giảng viên chốt.
- Chỉ c1 được gán hai lần, nên đồng thuận không phản ánh c2 và c3. Lỗi `gaze` ở c2 chỉ được phát hiện nhờ xem lại toàn clip:
  checker hiện không có luật nào nối `head=down` với `gaze`.
- Các luật `VISIBILITY_MIN` báo cả những cụm `occluded` hợp lệ (tay che, quay nghiêng); reviewer phải xem từng ca.
- Ranh giới half/closed dựa trên tỉ lệ mi che ước lượng từ độ mở mi; khi lớp mi vẽ dày, tỉ lệ này lệch vài phần trăm.

## 7. Đóng góp

Xem bảng trong [README.md](README.md#đóng-góp).
