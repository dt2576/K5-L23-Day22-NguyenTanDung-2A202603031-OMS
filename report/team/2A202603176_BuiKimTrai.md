# Báo cáo cá nhân Day 22 OMS — Bùi Kim Trại

- **Họ và tên:** Bùi Kim Trại
- **MSSV:** 2A202603176
- **Ngày thực hiện:** 08/12/2026
- **Vai trò:** Gán OMS/Pose phần B; kiểm bản BEFORE nhóm và đối chiếu seat với người phụ trách OMS.
- **Bộ dữ liệu:** `class-a-student`, ca sáng; SVIRO RGB tổng hợp, camera hàng ghế sau Renault Zoe; giấy phép CC BY-NC-SA 4.0.
- **Fork nhóm:** https://github.com/dt2576/K5-L23-Day22-NguyenTanDung-2A202603031-OMS

## Phần việc phụ trách

Theo phân công của nhóm, tôi phụ trách hai task CVAT local:

| Loại nhãn | Phạm vi ảnh | Task/job | Sản phẩm BEFORE |
|---|---|---|---|
| OMS | `d22_wa06.jpg`–`d22_wa10.jpg` | 49 | `trai_oms_before.xml` |
| Pose 17 | `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` | 50 | `trai_pose_before.xml` |

Tôi gán OMS bằng Shape với ba lớp `person`, `child_seat`, `item`; kiểm các thuộc tính `seat`, `age`, `belt`, `can_review` và cờ Occluded. Ghế trẻ em trống vẫn được gán, còn phần cố định của xe không được tính là item. Box ôm phần nhìn thấy của đối tượng.

Tôi dùng seat map `zoe_rear_v1`: S3 bên trái ảnh, S4 ở giữa, S5 bên phải ảnh; S1/S2 không quan sát được trên camera này. Seat được xác định theo vị trí hông trên bệ ghế. Với Pose, tôi giữ đủ ID 1–17, phân biệt phía ảnh, đánh dấu visible/occluded/outside theo căn cứ và đặt seat để nối với box OMS của cùng người.

## Đóng góp và kiểm chéo

### Gán lần đầu và bàn giao

Tôi hoàn thành phần gán lần đầu, lưu nhãn và bàn giao hai XML BEFORE riêng cho Dũng để ghép bài nhóm. Bản tự kiểm ghi nhận **9 box OMS** trên 5 ảnh và **5 skeleton Pose** trên 4 ảnh; mỗi skeleton đủ 17 ID. Tên và kích thước ảnh được đối chiếu với manifest, giữ nguyên 960 × 640.

Kết quả `normalize` và `check` tại thời điểm tự kiểm BEFORE là **0 ERROR, 2 REVIEW**. Hai loại nhãn có 7 ảnh duy nhất sau normalize vì w08/w09 xuất hiện trong cả OMS và Pose. Kết quả này chỉ phản ánh các luật checker đã chạy, không phải accuracy so với gold.

### Ca tự kiểm và quyết định có căn cứ

- **w08 — cờ review của trẻ:** box person S3 được gán `age=child`, `can_review=true`. Checker báo `R_PENDING`. Tôi giữ cờ theo guideline và ghi nhận đây là yêu cầu review có chủ đích; không tắt cờ chỉ để báo cáo hết cảnh báo.
- **w09 — scope Pose:** skeleton S5 có 5 điểm visible, 2 occluded và 10 outside, còn một mốc đầu visible. Theo quy tắc ít nhất 6 visible và có căn cứ đầu, đây là `UNCERTAIN_SCOPE`, tương ứng `R_SCOPE`. Tôi ghi nhận ca này để Dũng/Quang chốt, không tự đổi điểm thành visible để đủ số lượng và không xóa box person OMS.
- Tự kiểm còn ghi nhận cần rà cờ Occluded của ghế trẻ w08, bằng chứng belt của người cúi ở w09 và một số mốc Pose bị che. Các ghi chú này cần được phân biệt với lỗi đã sửa; báo cáo không tự đánh dấu `fixed` khi chưa có bằng chứng từ bản xuất sau sửa.

### Ca đã sửa theo review BEFORE của Dũng

Sau khi kiểm bản BEFORE, Dũng yêu cầu tôi rà lại Pose trên `d22_wa08.jpg`: chọn người áo đỏ bên phải ảnh, giữ `seat=S5`, kiểm và kéo **điểm 9 — khuỷu tay phía trái ảnh** về chỗ khuỷu tay gập. Vị trí gần `(x=553, y=423)` là gợi ý để tìm vùng cần xem; vị trí chốt phải dựa trên ảnh, không sao chép tọa độ máy móc.

Tôi đã sửa lại điểm 9 của người áo đỏ S5 trên w08 theo yêu cầu review, xuất lại bản Pose AFTER và gửi cho Dũng. Đây là ca tôi đã xử lý sau review của trưởng nhóm. Trạng thái hiện tại là **đã sửa và bàn giao AFTER**, chờ Dũng kiểm lại và tổng hợp vào bản nhóm. Các số liệu 0 ERROR, 2 REVIEW ở trên thuộc lượt tự kiểm BEFORE; báo cáo chưa có kết quả checker hoặc xác nhận nghiệm thu của Dũng cho bản AFTER.

### Kiểm chéo và phối hợp nhóm

Tôi đã hoàn tất đối chiếu seat w13/w20 với Hùng, người phụ trách OMS w11–w20. Các giá trị Pose của tôi được đưa ra đối chiếu là **w13: S3** và **w20: S5**. Việc kiểm nhằm bảo đảm skeleton và box person tương ứng dùng cùng seat; phần ghế do Hùng gán không được tự sửa từ task Pose của tôi.

Tôi cũng đã hoàn tất bước kiểm bản BEFORE Dũng ghép. Phạm vi kiểm gồm OMS đủ 20 ảnh, Pose đúng 8 ảnh theo đề, tên/kích thước ảnh khớp manifest, không thiếu hoặc trùng ảnh và không trộn XML đối chứng độc lập của Quang vào bản chính. Kết quả kiểm và quyết định cuối cần được dẫn đến phiếu QC/review log chung khi nhóm hoàn thiện các tệp này.

## Bằng chứng

| Bằng chứng | Nội dung kiểm lại |
|---|---|
| `trai_oms_before.xml` | 5 ảnh w06–w10; 9 box OMS tại thời điểm tự kiểm |
| `trai_pose_before.xml` | 4 ảnh w08/w09/w13/w20; 5 skeleton, đủ 17 ID mỗi skeleton |
| w08, task 49, person S3, object `4975` | Trẻ đã bật can_review; căn cứ giải thích `R_PENDING` |
| w09, task 50, skeleton S5, object `5017` | Ca 5 visible, 2 occluded, 10 outside; căn cứ `R_SCOPE` |
| Tin nhắn review của Dũng; `d22_wa08.jpg`, task 50, person áo đỏ S5, điểm 9 | Yêu cầu đưa điểm về khuỷu tay gập; vị trí gợi ý khoảng (553, 423). Tôi đã sửa, xuất lại Pose AFTER và gửi Dũng; chờ trưởng nhóm kiểm lại. |
| w13/w20, task 50 | Pose seat S3/S5 được dùng để đối chiếu với OMS của Hùng |
| `qc/review_log.csv`, `qc/qc_form.csv`, báo cáo nhóm (khi nhóm hoàn thiện) | Cần đối chiếu và bổ sung tham chiếu đến quyết định cuối, trạng thái xử lý và bằng chứng bàn giao |

Hai task được kiểm là `http://localhost:8080/tasks/49/jobs/49` và `http://localhost:8080/tasks/50/jobs/50`; các liên kết localhost chỉ có ý nghĩa trên máy CVAT tương ứng.

Để tái lập kiểm tra cá nhân, từ gốc repo đặt hai XML BEFORE đã làm sạch metadata vào `work/trai/before/`, rồi chạy:

```powershell
& '.\.venv\Scripts\python.exe' -E -X utf8 -m oms_lab normalize --input work/trai/before --manifest work/images.jsonl --out work/trai/normalized-before
& '.\.venv\Scripts\python.exe' -E -X utf8 -m oms_lab check --input work/trai/normalized-before --out reports/trai-before --config config/lab.yaml --fail-on-confirmed-errors
```

Môi trường của lượt kiểm: CVAT Community 2.74.1; Python 3.12; `oms_lab` 1.0.0; schema `oms_v1` và `pose17_v1`. Gói lớp đã được kiểm SHA-256, preflight không báo vấn đề và bộ test của toolkit đạt 33 test. Những kiểm tra kỹ thuật này không thay thế việc đối chiếu nhãn trên ảnh.

**Tài liệu và công cụ hỗ trợ:** `STUDENT_LAB.md`, `docs/GUIDELINE.md`, `config/seat_maps/zoe_rear.json`, `SUBMISSION.md`, bảng phân công Day 22 của nhóm và tài liệu CVAT về Shape/Skeleton. Tôi sử dụng ChatGPT/Codex để hỗ trợ giải thích guideline, chuẩn bị task, chạy kiểm tra XML và soạn báo cáo. Tôi chịu trách nhiệm kiểm lại nhãn và giải thích các quyết định của phần mình. Lượt tự kiểm không sử dụng gold, vì vậy không báo accuracy hay tự kết luận Release.
