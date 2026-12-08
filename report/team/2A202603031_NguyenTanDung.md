# Báo cáo cá nhân Day 22 OMS: Nguyễn Tấn Dũng

- **MSSV:** 2A202603031
- **Ngày thực hiện:** 08/12/2026
- **Vai trò:** Trưởng nhóm, ghép nhãn và kiểm tra bài nộp.
- **Gói đề:** Ca sáng `class-a`, dữ liệu SVIRO tổng hợp, camera hàng ghế sau Renault Zoe.

## Phần việc phụ trách

Tôi cài gói lớp và nhận các bản XML do thành viên xuất từ CVAT. Phạm vi tôi phụ trách là bộ nhãn nhóm gồm OMS trên 20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg` và Pose 17 điểm trên 8 ảnh theo manifest. Phần việc chính của tôi là bàn giao dữ liệu giữa các thành viên, đối chiếu phạm vi ảnh, tổng hợp XML BEFORE/AFTER và chạy kiểm tra, không phải trực tiếp gán toàn bộ ảnh.

## Đóng góp và kiểm chéo

- Giữ bản BEFORE riêng để so sánh. Gom các XML theo tên JPEG gốc và kiểm các ảnh có trùng hoặc thiếu trước khi tạo bản nhóm. Giữ riêng bộ gán độc lập của Quang, không ghép vào nhãn chính.
- Rà ca **`d22_wa08.jpg`** cùng kết quả đối chiếu. Tôi yêu cầu Trại chỉnh điểm 9 (khuỷu tay) của người áo đỏ phía phải ảnh, giữ ghế `S5`. Sau khi Trại xuất lại, chúng tôi đối chiếu XML để xác nhận điểm 9 thay đổi và vẫn giữ đúng phạm vi 8 ảnh Pose.
- Chốt giữ skeleton `S5` ở **`d22_wa09.jpg`** như một ca cần ghi chú: còn mốc đầu nhưng chỉ có 5 điểm nhìn rõ, dưới ngưỡng 6. Giữ cảnh báo `R_SCOPE` và box OMS riêng. Không thêm điểm giả để đủ số.
- Chạy `normalize` và `check` trên AFTER tại máy của mình. Kết quả: 20 ảnh OMS, 41 box, 10 skeleton trên 8 ảnh Pose, **0 ERROR và 9 REVIEW**. Tôi dùng số này để kiểm cấu trúc và tìm ca cần xem lại; các mục về dây an toàn và biên box vẫn phải đối chiếu ảnh theo phiếu QC.

## Bằng chứng

| Bằng chứng | Nội dung |
|---|---|
| [Manifest gói lớp](../../qc/pack_manifest.jsonl) | Tên ảnh gốc, kích thước và phạm vi Pose. |
| [Pose BEFORE](../../exports/before/pose.xml) và [Pose AFTER](../../exports/after/pose.xml) | Điểm 9 của người S5 trên w08 chuyển từ `(544.99, 399.46)` sang `(548.22, 407.64)`. |
| [Review log](../../qc/review_log.csv) | Ghi thay đổi w08 và quyết định giữ Pose w09. |
| [Phiếu QC của nhóm](../../qc/qc_form.csv) | Bằng chứng do reviewer đối chiếu trên ảnh; mục chưa đạt có ghi việc cần rà. |
| `reports/after/summary.json` | Tệp kết quả sinh ra trên máy khi chạy lệnh phía dưới. |

Lệnh tôi đã chạy trong PowerShell, tại thư mục repo:

```powershell
$py = '.\.venv\Scripts\python.exe'
& $py -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
& $py -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
```

**Công cụ hỗ trợ:** Tôi dùng ChatGPT để hỗ trợ ghép và đối chiếu XML, trình bày review log và kiểm câu lệnh. Quyết định về ca khó do người phụ trách ghi nhận; không dùng dự đoán AI thay cho bằng chứng trên ảnh.
