# Báo cáo Day 13 — Phạm Phú Nguyễn Hưng, 2A202604062

## 1. Kết luận trước
- **Mã số (MSSV):** `2A202604062` · **Task CVAT:** `D13-2A202604062` (Task 63, Job 62)
- **10 frame được giao:** `s01f14`, `s01f35`, `s02f05`, `s02f45`, `s03f23`, `s03f47`, `s04f14`, `s04f50`, `s05f11`, `s05f30`
- **Môi trường:** Windows 11 · Trình duyệt Cốc Cốc / Chrome · CVAT Server `v2.74.1` (Docker local `http://localhost:8080`)
- **Tổng số cuboid:** **85 cuboid** trên 10 frame (`s01f14`: 7, `s01f35`: 7, `s02f05`: 9, `s02f45`: 8, `s03f23`: 11, `s03f47`: 7, `s04f14`: 10, `s04f50`: 8, `s05f11`: 9, `s05f30`: 9). Hai frame ít nhất là `s01f14`, `s01f35`, `s03f47` (7 cuboid) vì đã lọc bỏ các cụm cây/cột và các vật ở xa quá thưa điểm hoặc ngoài ngưỡng 50 m.
- **Kết quả `selfcheck`:** **0/85** cuboid còn cảnh báo (sau khi sửa lại 13 cuboid lơ lửng/chìm/sai kích thước/sai class và xóa 4 shape nhiễu từ 17 cảnh báo ban đầu).
- **Đánh giá độ tin cậy:** Tin nhất ở hướng yaw và mặt tiếp xúc của các xe con/xe buýt gần (< 25 m) nhờ đối chiếu đa camera (`cam01`–`cam09`); phần yếu hơn là ước lượng chiều dài đầy đủ của các xe ở xa (> 35 m) hoặc bị xe trước che khuất một phần.
- **Cách dùng CVAT:**
  1. Đổi góc nhìn: kéo chuột trái để xoay khung 3D, kéo chuột phải để dời, lăn chuột để thu phóng, xoay nhìn thẳng từ trên xuống để quét toàn cảnh 360°.
  2. Vẽ và chỉnh cuboid: chọn label → bấm **Shape** → nháy đúp đặt hộp trong khung 3D, sau đó chỉnh tâm/dài/rộng/yaw ở **Top** và chỉnh đáy chạm đường/chiều cao ở **Side**, **Front**.
  3. Bật hướng & kiểm tra camera: bật **Appearance → Cuboid orientation** để căn vạch đỏ ngắn (`+X`) về đầu xe; chạy `python scripts/lab.py preview` để xem cuboid chiếu lên 7 ảnh camera.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ (`s01f14`, `s01f35`). Ảnh: `t1-s01f14-3d.png`, `t1-s01f14-top.png`, `t1-s01f35-3d.png`, `t1-s01f35-top.png`.

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| `s01f14` | Phía trước (`-y`) ở cạnh trên; `+x` sang trái, `+y` hướng xuống dưới | Phẳng, thấp hơn LiDAR khoảng `1,70 m` | ~45 m | Car, Bus, Pedestrian | Nhiều sedan trắng/bạc và xe buýt phía sau (`cam09`), xe ngược chiều bên trái (`cam05`, `cam06`) | Một số cụm điểm nhỏ sau hàng rào cây bên phải ở > 35 m |
| `s01f35` | Phía trước (`-y`) ở cạnh trên; `+x` sang trái, `+y` hướng xuống dưới | Phẳng, thấp hơn LiDAR khoảng `1,70 m` | ~46 m | Car, Truck, Cyclist | Xe con trắng và xe tải phía sau/bên trái (`cam09`, `cam05`), xe máy có người lái phía trước-phải (`cam07`) | Cụm điểm thưa sau bụi cây dải phân cách bên trái |

**Ba điều chỉ camera cho biết và ba điều chỉ LiDAR cho biết (từ `s01f14` và `s01f35`):**
- **Chỉ camera cho biết:** (1) Đầu hay đuôi xe (đèn pha trắng trước vs đèn hậu đỏ sau); (2) Phân biệt người đi bộ dắt xe (`Pedestrian`) hay đang lái (`Cyclist`), và phân biệt xe bán tải/xe tải (`Truck`) với `Car`; (3) Màu sắc, loại phương tiện bị che một phần sau bụi cây/dải phân cách.
- **Chỉ LiDAR cho biết:** (1) Khoảng cách chính xác theo mét (`dist_m`) và tọa độ 3D `(x, y, z)`; (2) Kích thước hình học thật (dài, rộng, cao) và độ cao đáy so với mặt đường; (3) Vật ở vùng góc mù giữa các camera (vùng phủ 360° liên tục).

**Tám frame lướt:**

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| `s02f05` | Cạnh trên (`-y`) | Nhiều xe buýt và xe con ở cả hai chiều đường |
| `s02f45` | Cạnh trên (`-y`) | Có xe con đỗ/chạy sau hàng rào cây xanh bên trái |
| `s03f23` | Cạnh trên (`-y`) | Xe phía trước chỉ quét được cản sau nên phải suy luận chiều dài |
| `s03f47` | Cạnh trên (`-y`) | Có `Cyclist` gần (~9,5 m) và xe ngược chiều sát dải phân cách |
| `s04f14` | Cạnh trên (`-y`) | Có xe van chở hàng (`Truck`) ngược chiều bên trái |
| `s04f50` | Cạnh trên (`-y`) | Có 2 `Cyclist` đi cùng chiều và xe bị che một phần phía trước |
| `s05f11` | Cạnh trên (`-y`) | Có xe tải thùng (`Truck`) phía sau và xe con kích thước nhỏ |
| `s05f30` | Cạnh trên (`-y`) | Nhiều xe con chạy song song ở khoảng cách gần 6–9 m |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | `s01f14`, `#3` | `Car` | Đúng (`92,0°`, ngược chiều `+y`) | Chạm đường (`z_bottom = -1,76 m`) | Đã kiểm Top/Side/Front + `cam01`/`cam03` | `4,17 × 1,70 × 1,50 m` (nằm trong khoảng Sedan) |
| (b) xe buýt hoặc xe tải | `s01f14`, `#7` | `Bus` | Đúng (`273,5°`, cùng chiều `-y`) | Chạm đường (`z_bottom = -1,70 m`) | Đã kiểm Top/Side/Front + `cam09` | `10,50 × 2,50 × 3,10 m` (nằm trong khoảng Xe buýt thường) |
| (c) người đi bộ hoặc xe hai bánh | `s01f14`, `#6` | `Pedestrian` | Đúng (`276,9°`) | Chạm đường (`z_bottom = -1,70 m`) | Đã kiểm Top/Side/Front + `cam08` | `0,70 × 0,70 × 1,80 m` (nằm trong khoảng Người lớn) |

- **Vòng hiệu chuẩn & vật bỏ qua:** Sau hiệu chuẩn thống nhất căn vạch đỏ `+X` về đầu xe và giữ đáy chạm mặt đường (`≈ -1,70 m`) kể cả khi phần thân dưới bị che. Đã bỏ qua các cụm cây/cột ven đường và các vật ở quá xa (> 50 m) hoặc quá thưa điểm (< 15–20% thể tích, `LOW_VISIBILITY`).

## 4. Bốn hiện tượng chất lượng (Bước 4)

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | `s01f14` (`#7`, Bus phía sau) / `t4-1-bong-che.png` / task `D13-2A202604062` | Xe con phía trước (`#1`) chắn tia LiDAR tới thân dưới của xe buýt phía sau | Chỉ thấy cụm điểm phần nóc/kính trên của xe buýt, mất toàn bộ phần bánh và thân dưới | Bật `occluded = 1`, kéo đáy cuboid xuống chạm mặt đường và suy luận đủ `L × W × H` của xe buýt |
| 2. Thưa ở xa | `s01f35` (`#7`, Car ở `45,80 m`) / `t4-2-thua-o-xa.png` / task `D13-2A202604062` | Khoảng cách xa (~46 m) làm các tia LiDAR phân kỳ theo góc, ít tia trúng bề mặt vật | Cụm điểm rất thưa, chỉ còn vài chục điểm rời rạc theo phương ngang | Đối chiếu camera xác nhận đúng xe con (~15–20% hình dạng), giữ cuboid; vật mờ hơn nữa thì bỏ qua (`LOW_VISIBILITY`) |
| 3. Phản xạ thấp / ít điểm bất thường | `s03f23` (`#3`, Car đen phía trước) / `t4-3-phan-xa-thap.png` / task `D13-2A202604062` | Sơn xe tối màu và kính hấp thụ/phản xạ xiên tia laser mạnh hơn bề mặt sáng | Chủ yếu thấy điểm ở cản sau và viền sáng, phần kính và nóc rất ít điểm | Không thu hẹp cuboid theo số điểm ít; vẫn giữ kích thước xe con đầy đủ và đối chiếu camera |
| 4. Điểm lạ | `s01f14` (vùng ngoài ranh mặt đường / tán cây) / `t4-4-diem-la.png` / task `D13-2A202604062` | Phản xạ đa đường hoặc tia chạm mép tán lá/cột nhỏ tạo cụm điểm lơ lửng | Một vài điểm đơn lẻ tách khỏi mặt đường (`z > 0 m` hoặc `1–2` điểm rời) | Không gán thành vật; đã xóa các shape 1 điểm khỏi bài nộp |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-2A202604062-bangA.csv` và `submission/D13-2A202604062-tukiem.csv`.

| Cuboid (frame, idx, class) | z (m) | h (m) | z đáy = z − h/2 (m) | dist_m (m) | r = √(x²+y²+z²) (m) | yaw_deg (°) | Nhận xét |
|---|---|---|---|---|---|---|---|
| `s01f14`, `#1`, `Car` | `-0,845` | `1,315` | `-1,502` | `19,83` | `19,84` | `274,4°` | Chạm đường (lệch < 0,3 m so với `-1,7 m`) |
| `s01f14`, `#3`, `Car` | `-1,010` | `1,500` | `-1,760` | `3,39` | `3,54` | `92,0°` | Chạm đường |
| `s01f35`, `#7`, `Car` | `-0,950` | `1,500` | `-1,700` | `45,80` | `45,81` | `270,0°` | Chạm đường |

- **(a) Gần nhất và xa nhất:** Gần nhất là `s01f14 #3` (`Car`, `dist_m = 3,39 m`, `r = 3,54 m`). Xa nhất là `s01f35 #7` (`Car`, `dist_m = 45,80 m`, `r = 45,81 m`).
- **(b) Kích thước so với bảng 4.3:** `s01f14 #6` (`Pedestrian`) có `0,700 × 0,700 × 1,800 m` (nằm trong khoảng Người lớn: dài/rộng `0,4–0,9 m`, cao `1,50–1,95 m`). `s01f14 #1` (`Car`) có `4,243 × 1,869 × 1,315 m` (chiều cao hơi thấp hơn mức `1,40 m` của bảng 4.3 vì phần nóc bị thiếu tia LiDAR ở phía sau).
- **(c) Hướng `yaw_deg`:** Xe cùng chiều phía trước/sau (`s01f14 #1`) có `yaw_deg = 274,4°` (gần `270°`); xe đi ngược chiều (`s01f14 #3`) có `yaw_deg = 92,0°` (gần `90°`).

**Mật độ theo khoảng cách (4 cuboid `Car` ở các `dist_m` khác nhau):**

| Cuboid (frame, idx, class) | dist_m (m) | Số điểm (`points_in`) |
|---|---|---|
| `s03f47`, `#2`, `Car` | `9,25` | `1122` |
| `s04f14`, `#3`, `Car` | `15,36` | `804` |
| `s03f23`, `#5`, `Car` | `24,57` | `174` |
| `s03f47`, `#7`, `Car` | `30,82` | `16` |

- **Quy luật mật độ:** Khi khoảng cách tăng gấp ~3,3 lần (từ `9,25 m` lên `30,82 m`), số điểm LiDAR trong cuboid giảm rất nhanh (từ `1122` điểm xuống còn `16` điểm, khoảng 70 lần), cùng xu hướng giảm mạnh theo bình phương khoảng cách và góc che khuất như đường cong chuẩn trên slide (0–10 m ~1968 điểm, 10–20 m ~718, 20–30 m ~214, 30–40 m ~72).
- **Tự kiểm & sửa cuboid:** Sau khi chạy `preview` và `selfcheck` (ban đầu có 17 cảnh báo), đã sửa 13 cuboid và xóa 4 shape nhiễu; tiêu biểu:
  1. `s01f14 #3` (`Car`): hạ đáy xuống chạm mặt đường (`z = -1,010 m`, `h = 1,500 m`) để hết cảnh báo lơ lửng `0,56 m`.
  2. `s01f14 #7` (`Bus`): đổi class từ `Car` sang `Bus`, bật `occluded = 1`, mở rộng kích thước `10,50 × 2,50 × 3,10 m` và hạ đáy chạm đường (`z_bottom = -1,70 m`).
  - Kết quả chạy lại `selfcheck`: **0/85** cuboid còn cảnh báo.
- **Đổi kiểm / QC chéo:**
  - Tự đối chiếu trực tiếp trên màn hình với bảng A (`D13-2A202604062-bangA.csv`) và phiếu tự kiểm (`D13-2A202604062-tukiem.csv`), các con số khớp 100%.
  - **QC repo bạn (`2A202604058` — Trần Nguyễn Phi Long, `K5-L2-DAY13-TranNguyenPhiLong-2A202604058-PointCloudCuboid`, commit `98d4530`):** Repo hiện chưa push bài làm (vẫn ở trạng thái template gốc); chạy `python scripts/check_submission.py` báo **3 lỗi** (`configs/lab.ini` chưa có `student`, `README.md` chưa đổi tiêu đề theo mẫu, `report/individual/MSSV_HoTen.md` chưa đổi tên/điền nội dung) và chưa có `submission/D13-2A202604058-bangA.csv`, `D13-2A202604058-tukiem.csv`. Đã phản hồi chi tiết để bạn bổ sung trước khi nộp.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
- **(a) Phía mô hình 3D:** Nhãn 3D đo bằng **mét** trong hệ tọa độ thực vì mô hình phát hiện 3D/xe tự hành cần biết khoảng cách và kích thước vật lý thật để lập kế hoạch chuyển động, còn pixel chỉ phụ thuộc góc nhìn camera và không bất biến theo khoảng cách. Vật thưa điểm cần quy tắc riêng (chỉ vẽ khi thấy ≥ 15–20% thể tích và đủ cơ sở từ camera) để tránh tạo nhãn đoán mò làm nhiễu tập huấn luyện.
- **(b) Cách dùng AI:**
  - Công cụ: Trợ lý AI lập trình/kiểm tra dữ liệu trong IDE.
  - Câu hỏi chính: Kiểm tra hệ tọa độ VF, viết script chiếu cuboid 3D lên ảnh camera để đối chiếu trực quan và rà soát các cuboid bị cờ của `selfcheck`.
  - Cách dùng kết quả: Đối chiếu từng cảnh báo với ảnh camera và điểm LiDAR trên CVAT để chỉnh lại đáy, class và kích thước, sau đó chạy lại `lab.py sync`.
- **(c) Điều còn chưa chắc:** Một số xe ở khoảng cách xa (`35–46 m`) hoặc bị che khuất một phần phía sau hàng rào cây có thể còn sai lệch nhẹ ở chiều dài suy luận (`±5–10%`).
