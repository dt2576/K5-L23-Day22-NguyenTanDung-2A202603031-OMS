# Báo cáo cá nhân Day 22 OMS — Nguyễn Trọng Hùng (2A202603146)

## Phần việc phụ trách

- **Họ tên / MSSV:** Nguyễn Trọng Hùng — `2A202603146`
- **Gói đề:** Ca sáng (`class-a`, seat map `zoe_rear_v1`, băng ghế sau gồm `S3`, `S4`, `S5`).
- **Phạm vi ảnh & loại nhãn:** Phụ trách gán và rà sửa nhãn **OMS** (`person`, `child_seat`, `item`) trên tổng cộng **15 ảnh** (không làm Pose):
  1. **Phần chính (10 ảnh có prelabel `d22_wa11.jpg`–`d22_wa20.jpg`):** Tạo task CVAT local (`class-a-hung-oms`), rà và sửa toàn bộ lỗi của `data/prelabels/work_noisy.xml`, xuất `hung_oms_before.xml` gửi trưởng nhóm (Dũng).
  2. **Phần hỗ trợ bổ sung (5 ảnh trống `d22_wa01.jpg`–`d22_wa05.jpg`):** Tạo task CVAT local riêng, gán mới hoàn toàn bằng `Shape` theo `docs/GUIDELINE.md` và bộ nhãn `config/cvat_oms_labels.json`, kiểm tra qua `oms_lab check` rồi xuất XML (`CVAT for images 1.1`, không kèm ảnh) bàn giao cho trưởng nhóm ghép `exports/before/oms.xml`.
- **Phối hợp & kiểm chéo:**
  - Đối chiếu mã ghế `person` trên các ảnh thuộc phạm vi Pose (`d22_wa01`, `d22_wa03`, `d22_wa04`, `d22_wa05`, `d22_wa13`, `d22_wa20`) để khớp 1-1 giữa `oms.xml` và `pose.xml`.
  - Kiểm chéo kết quả ghép `AFTER` (Mục 4) cho trưởng nhóm (Dũng).

## Đóng góp và kiểm chéo

- **Xử lý 10 ảnh prelabel (`d22_wa11.jpg`–`d22_wa20.jpg` — 24 box):**
  - Sửa lỗi layout `E_SEAT_LAYOUT` trên `d22_wa11.jpg` (`seat=S1` → `S3`) và bổ sung box `person` ghế `S5` bị bỏ sót.
  - Sửa 2 lỗi `E_SCHEMA` thiếu thuộc tính `belt` trên `d22_wa12.jpg` (`S3`) và `d22_wa19.jpg` (`S5`).
  - Xóa box `person` trùng ghế (`R_DUP_SEAT`) trên `d22_wa14.jpg` (`S3`).
  - Đổi 3 đồ vật bị prelabel gán nhầm thành `person` về đúng lớp `item`: thùng carton trên `d22_wa12.jpg` (`S5`), túi xách màu đen trong vùng tối trên `d22_wa16.jpg` (`S3`) và ba lô đỏ trên `d22_wa19.jpg` (`S3`).
  - Bổ sung và chuẩn hóa đủ **5 ca trẻ em** (`age=child`, `can_review=true`): `d22_wa13.jpg` (`S3`), `d22_wa15.jpg` (`S5`, đổi từ `adult` sang `child` và bổ sung `child_seat` bị sót), `d22_wa17.jpg` (`S3`), `d22_wa18.jpg` (`S3`), `d22_wa20.jpg` (`S5`).
- **Gán mới 5 ảnh trống (`d22_wa01.jpg`–`d22_wa05.jpg` — 8 box):**
  - `d22_wa01.jpg`: 1 `person` (`S3`, `adult`, `not_fastened`).
  - `d22_wa02.jpg`: 1 `person` (`S5`, `adult`, `not_fastened`).
  - `d22_wa03.jpg`: 2 `person` (`S3` và `S5`, `adult`, `not_fastened`).
  - `d22_wa04.jpg`: `child_seat` (`S3`) và `person` (`S3`, `age=child`, `not_fastened`, `can_review=true`).
  - `d22_wa05.jpg`: `child_seat` (`S3`) và `person` em bé sơ sinh (`S3`, `age=child`, `belt=unknown` do ảnh rất tối, `can_review=true`); ghế `S5` trống.
- **Hai ca điển hình đã phát hiện và giải quyết:**
  1. **`d22_wa20.jpg` (ảnh có Pose):** Bản prelabel bỏ sót hoàn toàn bé trai ở `S5`. Sau khi bổ sung box `person` (`age=child`, `can_review=true`), trong bước tự kiểm trước khi gửi trưởng nhóm đã phát hiện thuộc tính `seat` đang để mặc định `S3` và sửa kịp thời thành **`S5`** để khớp ghế `child_seat` và skeleton Pose của Trại.
  2. **`d22_wa05.jpg` (ảnh cực tối, có Pose):** Vùng ghế sau gần như tối đen ở độ sáng gốc; đã tăng sáng kiểm tra kỹ để xác nhận đúng `child_seat` và em bé sơ sinh nằm ngược tại `S3` (để `belt=unknown` và bật `can_review=true`) đồng thời xác nhận ghế `S5` trống, tránh bỏ sót trẻ.
- **Kiểm chéo:**
  - Chốt danh sách mã ghế `person` trên `d22_wa13.jpg` (`S3`), `d22_wa20.jpg` (`S5`) với Trại và `d22_wa01` (`S3`), `d22_wa03` (`S3`, `S5`), `d22_wa04` (`S3`), `d22_wa05` (`S3`) cho nhóm Pose.
  - Nhận kiểm chéo phần ghép `AFTER` (Mục 4) cho trưởng nhóm (Dũng).

## Bằng chứng

- **Prelabel `data/prelabels/work_noisy.xml` trước khi sửa (`reports/noisy/issues.csv`):** `10 ảnh, 19 box, 3 ERROR, 1 REVIEW`:
  - `E_SEAT_LAYOUT`: `d22_wa11.jpg` (`865da63d190cf090-b1`, `S1`).
  - `E_SCHEMA` (missing `belt`): `d22_wa12.jpg` (`aa8c7f45444d6f79-b2`), `d22_wa19.jpg` (`d040befb22eec86a-b2`).
  - `R_DUP_SEAT`: `d22_wa14.jpg` (`16596c5ce08d9d01-b1|16596c5ce08d9d01-b2`, `S3`).
- **Kết quả checker trên `hung_oms_before.xml` (`d22_wa11.jpg`–`d22_wa20.jpg`):** `10 ảnh, 24 box, 0 ERROR, 5 REVIEW` (đúng 5 cờ `R_PENDING` của 5 trẻ đã bật `can_review=true`):
  - `d22_wa13.jpg` (`a227a59d85cedf62-b2`, `S3`), `d22_wa15.jpg` (`74ee075b719f8332-b3`, `S5`), `d22_wa17.jpg` (`1de5b86e08166adf-b3`, `S3`), `d22_wa18.jpg` (`a9386ad6dd959ee4-b1`, `S3`), `d22_wa20.jpg` (`693a2f20979fcd5f-b1`, `S5`).
- **Kết quả checker trên bản OMS `d22_wa01.jpg`–`d22_wa05.jpg`:** `5 ảnh, 8 box, 0 ERROR, 2 REVIEW` (đúng 2 cờ `R_PENDING` của 2 trẻ đã bật `can_review=true`):
  - `d22_wa04.jpg` (`7fceb871ac636a18-b2`, `S3`), `d22_wa05.jpg` (`ccd364e53932983f-b2`, `S3`).
- **Tài liệu và công cụ tham khảo:** Sử dụng `STUDENT_LAB.md`, `docs/GUIDELINE.md`, `SUBMISSION.md` của repo đề và checker `oms_lab`; có dùng trợ lý AI để giải thích lệnh CLI, tăng sáng hỗ trợ quan sát ảnh tối và đọc kết quả checker, đồng thời tự thao tác vẽ và kiểm tra toàn bộ 15 ảnh trên CVAT local trước khi xuất bàn giao.
