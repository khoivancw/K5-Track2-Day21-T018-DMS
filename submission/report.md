# Day 21 DMS · Báo cáo QC nhóm T018

Nhóm dùng gói `g01`, gồm ba clip 480 frame ở 30 fps (`g01-c1` `synthetic_rgb`, `g01-c2` `simulated_gray`, `g01-c3` `synthetic_rgb`) và 12 ảnh landmark (9 ảnh tổng hợp + 3 ảnh người thật LaPa `g01-c1r`, `g01-c2r`, `g01-c3r`). Mỗi lượt có sáu ZIP chỉ chứa nhãn. Hai ZIP `c1-r2` giữ riêng để đo đồng thuận độc lập trên `g01-c1` và ba ảnh tổng hợp của clip này. Bản `after` dùng các bản xuất mới từ bốn Task `c1`, `c3` trên CVAT local; hai bản xuất `c2` giữ nguyên vì lượt kiểm tra đầu ghi nhận 0 cờ.

## Kết quả trước và sau QC

| Phép kiểm | Trước QC | Sau QC |
| --- | ---: | ---: |
| Số frame đọc được | 1.440 | 1.440 |
| Số điểm landmark đọc được | 600 | 600 |
| Cờ tự động | 32 (9 lỗi quy tắc, 23 cờ review) | 1 cờ review, 0 lỗi quy tắc, 0 blocker |
| Tầng A · Frame có lỗi nhất quán trạng thái hoặc thiếu lý do review | 149/1.440 (10,35%) | 0/1.440 (0,00%) |
| Tầng A · Điểm landmark sai group hoặc thiếu lý do `outside` | 94/600 (15,67%) | 0/600 (0,00%) |
| Tầng B · Khoảng sự kiện sai loại, thời lượng hoặc mốc | 6/8 (75,00%) | 0/4 (0,00%) |
| Quyết định QC theo `dms_lab qc` | **Rework (batch)** | **Release** (trên mẫu đã kiểm) |

Mỗi tầng dùng mẫu số riêng và không cộng gộp. Mẫu số sự kiện là số khoảng sự kiện ghi nhận trong từng bản xuất (lượt `after` có 3 sự kiện `confirmed` và 1 sự kiện `pending` hợp lệ ở cuối clip `g01-c1`).

## Ca khó, ca sửa và bằng chứng

- **`g01-c1` (trạng thái và sự kiện).** Đối chiếu video từng mốc chuyển trạng thái mắt: chốt `eyes_closed` tại 18–33 (16 frame) và 278–293 (16 frame). Đoạn 468–479 (12 frame) bị cắt ở cuối clip nên giữ `pending` kèm `review_reason=partial_event` — đây là cờ review duy nhất còn lại. Đoạn mắt lệch 140–147 (mắt trái `closed`, mắt phải `open`) đặt `eye=unknown`, `eyes_closed_event=unknown` và `review_reason=asymmetric`. Đoạn 71–109 là `talk`; đoạn há miệng 331–359 dài 29 frame (<30 frame) giữ `mouth=yawn` nhưng `yawn_event=false`.
- **`g01-c1r` (ảnh LaPa quay nghiêng).** Gom box mặt và đủ 7 cụm skeleton (50 điểm) vào cùng một group, xử lý dứt điểm cờ `BAD_GROUP` của lượt `before`.
- **`g01-c2` (phân tâm, `simulated_gray`).** Không có sự kiện dương: đoạn 20–30 cầm điện thoại nhưng mắt nhìn đường (`gaze=road`), đoạn 55–79 cúi đầu không có điện thoại (`gaze=other`), đoạn 118–125 quay hẳn mặt đi đánh dấu `outside` (`unknown` toàn bộ), đoạn 267–295 nhìn điện thoại dài 29 frame (<30 frame), đoạn 334–337 chớp mắt 4 frame (<16 frame).
- **`g01-c3` (che khuất).** Kính trắng đeo suốt clip vẫn gán bình thường. Bổ sung `review_reason` trên video và `visibility_reason` cho các cụm `outside` tương ứng: khẩu trang `mask` (70–99, 349–381; ảnh `f00095`), mờ nặng `blur` (127–135), tay che mắt trái `hand` (164–177; ảnh `f00170`), kính râm `sunglasses` (217–246; ảnh `f00217`). Đoạn nhắm mắt 15–29 dài 15 frame (=0,5 s, dưới ngưỡng >0,5 s) đặt `eyes_closed_event=false`; sự kiện ngáp 282–311 đủ 30 frame được giữ `confirmed`.

Toàn bộ 32 cờ của lượt `before` và cách xử lý nằm ở [review_log.csv](qc/review_log.csv).

## Đồng thuận độc lập và phân xử (`g01-c1` vs `c1-r2`)

Kết quả `compare --intersect` ([agreement.json](qc/agreement.json)):

- **Sự kiện:** đồng thuận tuyệt đối **F1 = 1,00** (`TP=2, FP=0, FN=0`, `start_err=0`, `end_err=0` cho cả hai sự kiện 18–33 và 278–293; đoạn 468–479 cùng là `pending` và bị loại khỏi phép đo positive).
- **Trạng thái theo frame:** lệch **47/480 frame (9,79%)** ở đúng hai trường `gaze` và `phone_event`, còn `eye_left`, `eye_right`, `eye`, `mouth`, `head`, `yawn_event`, `eyes_closed_event` đạt **100% đồng thuận** (`Cohen's kappa = 1,00` với các trường có nhiều lớp). Soi dữ liệu cho thấy 47 frame lệch rơi đúng 4 đoạn mắt nhắm (`18–33`, `193–195`, `278–293`, `468–479`) khi đầu vẫn hướng thẳng (`head=front`) và không có điện thoại: bản `after` giữ `gaze=road, phone_event=false`, còn `c1-r2` đặt `unknown`. **Phân xử:** giữ bản `after` vì khớp quy ước của bản mẫu demo (`demo/offline/exports/after/day21-demo-state-demo-vid01.xml`).
- **Landmark (3 ảnh tổng hợp `f00024`, `f00143`, `f00292`):** **107/150 điểm** trong dung sai ±5 px, **43 điểm** vượt dung sai, **NME = 1,64%**, trạng thái `visible` đồng thuận 150/150. Soi chồng điểm trực quan lên ảnh gốc cho thấy cả hai bản đều bám đúng nét khuôn mặt; sai khác >5 px chủ yếu nằm ở độ giãn theo trục ngang `x` dọc lông mày (`longmaytrai`, `longmayphai`) và viền môi (`moingoai`, `moitrong`), không lệch vùng hay đảo ID. **Phân xử:** giữ bản `after`.

## Quyết định QC và hạn chế

**Quyết định: Release (trên mẫu đã kiểm).** Tất cả 54/54 mục trên [qc_form.csv](qc/qc_form.csv) đã được đối chiếu với video gốc, 12 ảnh landmark, manifest và bản xuất (không còn mục treo). Tỷ lệ lỗi xác nhận sau sửa đạt 0% ở cả ba tầng (≤5%), không còn lỗi nghiêm trọng hay lỗi hệ thống chưa xử lý ([qc_summary.json](qc/qc_summary.json)). Quyết định này chỉ có giá trị cho mẫu kiểm tra của bài lab, không phải cam kết mức sản phẩm hay Euro NCAP.

**Hạn chế ghi nhận:**

1. **Không có đáp án gold:** nhóm chưa đối chiếu được với gold của giảng viên trước khi nộp, nên số liệu `c1` vs `c1-r2` chỉ phản ánh độ đồng thuận nội bộ, không phải độ chính xác tuyệt đối.
2. **Quy ước `gaze` khi nhắm mắt giữa các clip:** bản `c1` giữ `gaze=road` khi `eye=closed` (khớp demo), trong khi `c2` (334–337) và `c3` (14–32) đặt `gaze=unknown`. Cần thống nhất rõ luật này trong phiên bản guideline tiếp theo để tránh lệch hệ thống giữa annotator.
3. **Ảnh thật LaPa `g01-c1r` (góc nghiêng):** 13 điểm nửa mặt bị tự che đang đặt `outside` (`out_of_image`) thay vì ước lượng `occluded` (`pose`), có thể làm giảm điểm vị trí khi chấm với nhãn gốc LaPa; ngoài ra `face_uid` trên ảnh này ghi `g01-c1-drv` thay vì `g01-c1r-drv` (checker không báo lỗi nhưng nên chuẩn hóa lại ở lượt xuất sau).
4. **Cỡ mẫu và phạm vi đo đồng thuận:** chỉ có 3 clip tổng hợp 16 s + 3 ảnh thật, và phép đo độc lập chỉ phủ clip `c1`, chưa bao phủ clip `c2` (ảnh xám mô phỏng) và `c3` (che khuất mạnh).
