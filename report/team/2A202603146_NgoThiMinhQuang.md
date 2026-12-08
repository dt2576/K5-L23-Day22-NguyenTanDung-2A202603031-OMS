# Báo cáo cá nhân Day 22 OMS — Ngô Thị Minh Quang

- **Họ tên:** Ngô Thị Minh Quang
- **MSSV:** `2A202603146`
- **Gói dữ liệu:** `class-a-student`, ca sáng; ảnh `d22_wa*.jpg`.
- **Vai trò:** Gán đối chứng độc lập, kiểm chéo và lập hồ sơ QC.

## Phần việc phụ trách

Tôi thực hiện hai task riêng trên CVAT local, gán từ ảnh gốc theo `docs/GUIDELINE.md` và seat map `config/seat_maps/zoe_rear.json`.

| Công việc | Phạm vi | Sản phẩm đã xuất |
|---|---|---|
| Gán OMS đối chứng | `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg` | `quang_oms_doclap.xml`: 5 ảnh, 14 box thuộc các lớp `person`, `child_seat`, `item` |
| Gán Pose đối chứng | `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` | `quang_pose_doclap.xml`: 3 ảnh, 4 skeleton, mỗi skeleton có 17 ID |
| Kiểm chéo và ghi QC | Bản nhóm gồm 20 ảnh OMS và 8 ảnh Pose được bàn giao ngày 08/12/2026 | Phiếu QC 8 mục, review log và ghi chú bàn giao |

Hai XML đối chứng được xuất theo **CVAT for images 1.1**, không kèm ảnh và được bàn giao riêng cho Dũng. Hai lượt gán được giữ riêng khi đối chiếu; XML đối chứng không thay cho bản `BEFORE` hoặc `AFTER` của nhóm.

## Đóng góp và kiểm chéo

### Đối chiếu hai lượt gán

Tôi đối chiếu đối tượng theo tên ảnh, vị trí trên ảnh và mã ghế, thay vì dùng số thứ tự shape giữa các task làm khóa ghép. Seat được xác định theo vị trí hông: `S3` bên trái ảnh, `S4` ở giữa và `S5` bên phải ảnh; camera này không sử dụng `S1`, `S2`.

Các ca điển hình:

- **`d22_wa17.jpg`, person S3:** Cả hai lượt đều gán `age=child`, nhưng bản độc lập của tôi còn `can_review=false`, trong khi bản nhóm là `true`. Đối chiếu guideline xác định trẻ cần bật cờ này, vì vậy ghi nhận giữ `true` trong bản nhóm. Bản độc lập gốc được giữ để làm bằng chứng bất đồng.
- **`d22_wa08.jpg` và `d22_wa20.jpg`, Pose bên phải ảnh:** Bản độc lập của tôi gắn `seat=S3` cho skeleton bên phải; bản nhóm dùng `S5`, phù hợp vị trí người và box OMS. Tôi ghi nhận sai khác để đối chiếu với bản nhóm, không dùng thuộc tính ghế của bản độc lập thay cho bản đã kiểm.
- **`d22_wa08.jpg`, Pose S5, điểm 9:** Đối chiếu XML trước và sau sửa của Trại cho thấy tọa độ thay từ `(544.99, 399.46)` thành `(548.22, 407.64)`. Ghi nhận thay đổi đã có trong bản nhóm được nhận kiểm; không suy ra toàn bộ skeleton đã đúng chỉ từ một điểm được sửa.
- **`d22_wa09.jpg`, Pose S5:** Skeleton có mốc đầu nhưng chỉ có 5 điểm `visible`, dưới ngưỡng 6 của guideline. Giữ cảnh báo `R_SCOPE` và dẫn quyết định giữ skeleton của Dũng trong review log; không thêm điểm nhìn thấy giả để vượt ngưỡng.

### Hoàn thành phiếu QC và ghi vấn đề cần xử lý

Tôi điền đủ 8 câu trong [phiếu QC](../../qc/qc_form.csv), có câu trả lời, bằng chứng và người kiểm. Kết quả trên bản nhận kiểm là **6 `yes`, 2 `no`**:

- **Mục 5 — belt:** Chưa đủ căn cứ chốt toàn bộ. Person S3 tại `wa12` và `wa18` đang là `not_fastened`, nhưng vùng vai–hông tối, cần reviewer xem lại bằng chứng. Nếu không xác định được thì dùng `unknown`.
- **Mục 7 — biên box:** Box trẻ ở `wa05` và `wa18` chưa bao hết phần chân/bàn chân nhìn thấy về phía dưới trái. Ghi yêu cầu chủ task chỉnh biên, kiểm cờ `occluded` rồi xuất lại.
- **Pose `wa05`/S3:** Ghi thêm yêu cầu rà vị trí vai, hông, gối và cổ chân theo ảnh, vì đủ 17 ID chưa bảo đảm các điểm nằm đúng bộ phận.

Tôi giữ nguyên 17 mục trong review log nhận được và bổ sung 5 mục từ lần kiểm này, thành **22 mục** trong [review log](../../qc/review_log.csv). Các vấn đề chưa có XML sửa xác nhận được giữ ở trạng thái `open` hoặc `confirmed`, không đổi thành `fixed`.

## Bằng chứng

| Bằng chứng | Kết quả hoặc vị trí cần xem |
|---|---|
| `quang_oms_doclap.xml` | 5 ảnh, 14 box; bàn giao riêng cho trưởng nhóm |
| `quang_pose_doclap.xml` | 3 ảnh, 4 skeleton; bàn giao riêng cho trưởng nhóm |
| [Phiếu QC](../../qc/qc_form.csv) | Đủ 8 mục; mục 5 và 7 chưa đạt trên bản nhận kiểm |
| [Review log](../../qc/review_log.csv) | 22 mục; 5 mục bổ sung nêu vấn đề box, belt và Pose |
| [Ghi chú QC của Quang](quang_qc_notes.txt) | Phạm vi kiểm, số lượng nhãn, bất đồng và việc cần làm trước khi chốt |
| Bản nhóm `oms.xml`, `pose.xml` nhận ngày 08/12/2026 | OMS: 20 ảnh, 41 box gồm 20 `person`, 15 `child_seat`, 6 `item`; Pose: 8 ảnh, 10 skeleton |

Kiểm cấu trúc bản nhóm bằng các hàm chuẩn hóa và checker của repo cho kết quả **0 ERROR, 9 REVIEW**. Trong đó có 8 `R_PENDING` do trẻ đã bật `can_review=true` và 1 `R_SCOPE` tại `wa09`/S5. Tên và kích thước ảnh khớp manifest ca sáng; 10 skeleton có box `person` cùng ảnh, cùng ghế và đủ ID 1–17.

Kết quả trên phản ánh bản đã nhận kiểm, chưa phải xác nhận bản nộp cuối đã sửa hết. Trưởng nhóm cần nhận XML sửa, đối chiếu các vấn đề còn mở và chạy lại bước kiểm bài nộp trước khi chốt tag. Tôi không tính tỷ lệ lỗi theo gold riêng của Coach hoặc tự kết luận Release.

Tài liệu sử dụng: [đề thực hành](../../STUDENT_LAB.md), [guideline nhãn](../../docs/GUIDELINE.md), [hướng dẫn nộp](../../SUBMISSION.md) và công cụ `oms_lab` trong repo.
