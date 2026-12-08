# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm dùng gói ca sáng `class-a-student` (`class-a)): 20 ảnh RGB tổng hợp từ SVIRO, camera hàng ghế sau Renault Zoe, kích thước 960 × 640. Ảnh bài làm có tên `d22_wa01.jpg`–`d22_wa20.jpg`. Theo [manifest gói lớp](../../qc/pack_manifest.jsonl), chỉ tám ảnh `w01`, `w03`, `w04`, `w05`, `w08`, `w09`, `w13`, `w20` có nhãn Pose.

[Seat map Zoe Rear](../../config/seat_maps/zoe_rear.json) quy định `S3` bên trái ảnh, `S4` ở giữa và `S5` bên phải ảnh. Với người, nhóm xác định ghế theo vị trí hông và đối chiếu mã ghế trên skeleton với box OMS của cùng người. Dữ liệu SVIRO do DFKI cung cấp theo [CC BY-NC-SA 4.0](../../data/licenses/SVIRO.md). Ảnh của lớp, gói ZIP và nhãn khởi tạo không thuộc hồ sơ đưa lên fork public.

## Before/after và ca khó

Nhóm nhận XML nhãn từ các task CVAT riêng, ghép theo tên JPEG gốc và giữ nguyên bản BEFORE. Bản gán độc lập của Quang chỉ dùng để kiểm chéo, không dùng làm đầu vào ghép nhãn chính. AFTER thay đổi những điểm nhóm đã có căn cứ xử lý.

| Chỉ số kiểm tra | BEFORE | AFTER |
|---|---:|---:|
| Ảnh OMS | 20 | 20 |
| Box OMS (`person` / `child_seat` / `item`) | 41 (20 / 15 / 6) | 41 (20 / 15 / 6) |
| Ảnh Pose / skeleton | 8 / 10 | 8 / 10 |
| ERROR / REVIEW | 0 / 9 | 0 / 9 |

Tại năm ảnh OMS gán đối chứng (`w08`, `w11`, `w13`, `w15`, `w17`), hai bản ghép được 14/14 cặp box ở ngưỡng IoU 0,50 và không có box dư ở hai phía trong mẫu đó. Đây là số đo đối chiếu nội bộ, không phải điểm so với gold của ca.

- **`d22_wa08.jpg`, Pose S5:** Bản đối chứng dùng S3 cho người phía phải ảnh, còn bản nhóm dùng S5. Giữ S5 theo seat map và theo box OMS cùng người. Trại chỉnh điểm 9 của người áo đỏ; tọa độ từ `(544.99, 399.46)` sang `(548.22, 407.64)`. Bản xuất sau sửa được ghép cùng các ảnh Pose còn lại.
- **`d22_wa09.jpg`, Pose S5:** Hình còn mốc đầu nhưng chỉ có 5 điểm nhìn rõ (ID 5, 7, 9, 11, 13), dưới ngưỡng 6. Trưởng nhóm chốt giữ skeleton và ghi rõ ngoại lệ `R_SCOPE`. Không gán thêm điểm để đủ số và không xóa box OMS.
- **`d22_wa17.jpg`, person S3:** Hai bản đều nhận là trẻ nhưng khác giá trị `can_review`. Giữ `true` trong bản nhóm theo guideline và giữ bất đồng trong review log.

## QC và quyết định bàn giao

[Phiếu QC](../../qc/qc_form.csv) ghi sáu mục `yes` và hai mục `no` trong lượt Quang rà; [review log](../../qc/review_log.csv) lưu quyết định và ca chưa chốt. Tám cảnh báo `R_PENDING` là cờ `can_review` trên nhãn trẻ đã được reviewer ghi nhận. Cảnh báo còn lại là phạm vi Pose w09. Việc chỉnh một điểm Pose ở w08 không làm các cờ này biến mất.

**Đề xuất bàn giao: Hold.** Checker chưa phát hiện lỗi kỹ thuật, nhưng phiếu QC còn hai mục chưa đủ căn cứ để chốt:

| Mục | Ca cần kiểm | Cách chốt |
|---|---|---|
| Dây an toàn | `w12/S3`, `w18/S3` | Mở ảnh và xác nhận trạng thái theo bằng chứng; nếu không nhìn đủ để phân loại, dùng `unknown`. |
| Biên box và che khuất | `w05/S3`, `w18/S3` | Rà vùng chân hiện rõ, chỉnh biên nếu thiếu; chỉ đổi cờ `occluded` nếu ảnh cho thấy có phần bị che. |

Nếu nhóm sửa sau lượt QC này, cần xuất OMS AFTER mới, kiểm lại đúng các ca đã sửa và cập nhật phiếu QC, review log. Mức Hold là đề xuất theo bằng chứng nhóm có, không phải kết quả chấm tự động hay kết luận về độ chính xác trên gold.

## Phân công và lệnh chạy lại

Danh sách chính thức và mã sinh viên xem [TEAM.md](../../TEAM.md). Phần việc có bằng chứng bàn giao: Dũng tổng hợp XML và chạy checker; Hùng gán OMS `w01`–`w05` và rà prelabel OMS `w11`–`w20`; Trại gán OMS `w06`–`w10`, phụ trách Pose `w08`, `w09`, `w13`, `w20` và xuất lại sau chỉnh w08; Quang gán đối chứng trên 5 ảnh OMS, 3 ảnh Pose và lập phiếu QC. Bốn ảnh Pose `w01`, `w03`, `w04`, `w05` được giữ nguyên từ bộ BEFORE của nhóm.

Sau khi cài cùng gói lớp theo [hướng dẫn](../../STUDENT_LAB.md), chạy từ gốc repo trong PowerShell:

```powershell
$py = '.\.venv\Scripts\python.exe'
& $py -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
& $py -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
& $py -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
& $py -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
& $py -m oms_lab compare --before reports/before --after reports/after --out reports/compare
& $py -m oms_lab strip-metadata
& $py -m oms_lab verify-submission
```

Nhóm dùng ChatGPT để hỗ trợ kiểm cấu trúc và ghép XML, trình bày nhật ký review. Đối chiếu trên ảnh và quyết định QC do người phụ trách xác nhận.
