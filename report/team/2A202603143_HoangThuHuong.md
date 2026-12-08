# Báo cáo cá nhân Day 22 OMS

- Họ tên: Nguyễn Tấn Dũng
- MSSV: 2A202603031
- Ca: sáng (`class-a`), gói `class-a-student`
- Vai trò trong nhóm: Người A (gán ảnh trống `w01`–`w05`, pose trên `w01`, `w03`, `w04`, `w05`)

## Phần việc phụ trách

**Phạm vi ảnh**

| Ảnh | prelabel | pose_required | Việc |
|---|---|---|---|
| `d22_wa01.jpg` | none | true | Vẽ OMS và pose |
| `d22_wa02.jpg` | none | false | Chỉ vẽ OMS |
| `d22_wa03.jpg` | none | true | Vẽ OMS và pose |
| `d22_wa04.jpg` | none | true | Vẽ OMS và pose |
| `d22_wa05.jpg` | none | true | Vẽ OMS và pose |

**Loại nhãn**

- OMS (box, CVAT for images 1.1): `person` (thuộc tính `seat`, `age`, `belt`, `can_review`), `child_seat` (`seat`), `item` (`seat`). Mã ghế theo seat map `config/seat_maps/zoe_rear.json`.
- Pose: skeleton `person` 17 điểm, thuộc tính `seat` trùng box `person` cùng ảnh. Điểm không thấy đặt `outside=1`.

**Nhóm việc đã làm**

- Cài gói lớp bằng `python -m oms_lab install-pack`: kiểm SHA-256 của 20 ảnh, tạo `work/images.jsonl` và `qc/pack_manifest.jsonl`.
- Tạo task CVAT local cho phần của mình: `class-a-Nhom01-OMS-A` (task 42, 5 ảnh, segment 5, overlap 0, 1 job) và `class-a-Nhom01-Pose-A` (task 43, 4 ảnh, segment 4, overlap 0, 1 job). Đã kiểm thứ tự frame, kích thước 960×640 và schema label. Không upload `work_noisy.xml` vì 5 ảnh này là `prelabel=none`.
- Gán OMS trên 5 ảnh (8 box) và pose trên 4 ảnh (5 skeleton). Kết quả lượt gán đầu:

| Ảnh | OMS | Pose |
|---|---|---|
| `d22_wa01` | person S3 adult, belt=not_fastened | S3, 15/17 điểm thấy |
| `d22_wa02` | person S5 adult, belt=not_fastened | không yêu cầu |
| `d22_wa03` | person S3 adult, belt=unknown, can_review=true; person S5 adult, belt=not_fastened | S3 10/17; S5 15/17 |
| `d22_wa04` | person S3 child, belt=not_fastened; child_seat S3 | S3 17/17 |
| `d22_wa05` | person S3 child, belt=unknown; child_seat S3 | S3 10/17 |

- Export riêng hai task của mình sau lần gán đầu, chỉ annotation (không kèm ảnh): `work/exports/huong_oms_before.xml` và `work/exports/huong_pose_before.xml`, đã kiểm thứ tự ảnh, kích thước và đối chiếu skeleton với box `person` cùng ảnh, cùng ghế.

## Đóng góp và kiểm chéo

**Đóng góp cụ thể**

- Tạo task CVAT và kiểm cấu hình (thứ tự ảnh, kích thước, segment, label) trước khi gán.
- Gán xong OMS `w01`–`w05` (8 box) và pose trên 4 ảnh (5 skeleton), export bản before theo đúng định dạng CVAT for images 1.1 (chỉ annotation).
- Tự phát hiện lỗi ở lượt gán đầu: `wa04` và `wa05` có skeleton S3 nhưng thiếu box `person` S3 — đã sửa trước khi giao reviewer, đối chiếu bằng export lại.

## Bằng chứng

- `qc/pack_manifest.jsonl`: manifest do `install-pack` tạo (giữ nguyên).
- Task CVAT local: OMS task 42 / job 42 (frames 0–4 = `d22_wa01`–`d22_wa05`), Pose task 43 / job 43 (frames 0–3 = `d22_wa01`, `d22_wa03`, `d22_wa04`, `d22_wa05`).
- Export cá nhân lượt đầu (trên máy, không commit): `work/exports/huong_oms_before.xml` (8 box, 5 ảnh) và `work/exports/huong_pose_before.xml` (5 skeleton, 4 ảnh).
