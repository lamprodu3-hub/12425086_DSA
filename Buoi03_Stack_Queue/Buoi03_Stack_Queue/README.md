# Buổi 3: Stack & Queue (C# Console) — Mô tả & Ví dụ Kết quả Chạy Chương trình

Tài liệu này tổng hợp chức năng, cấu trúc menu và các kịch bản **Đầu vào (Input) – Đầu ra (Output)** minh họa dựa trên mã nguồn thực tế của từng tệp `.cs` trong dự án `Buoi3_Stack_Queue`.

> **Lưu ý:** Tất cả các chương trình đều là ứng dụng Console tương tác qua `Console.ReadLine()` và có sử dụng `Console.Clear()` để làm mới màn hình khi khởi chạy từng bài.

---

## 1. `Program.cs` — Menu điều phối chính

### Chức năng
* Thiết lập `Console.OutputEncoding = Encoding.UTF8` và `Console.InputEncoding = Encoding.UTF8` để hiển thị và nhập tiếng Việt có dấu.
* Hiển thị menu gồm 13 lựa chọn tương ứng với các lớp `Bai1`–`Bai6` và `TH04`–`TH10` (`0` để thoát).

### Ví dụ chạy chương trình
```text
============ BUỔI 3: STACK & QUEUE ============
--- Bài tập áp dụng ---
 1. Bài 1: Kiểm tra tính đúng đắn của biểu thức
 2. Bài 2: Mô phỏng lịch sử trình duyệt web
 3. Bài 3: Mô phỏng Function Call Stack
 4. Bài 4: Mô phỏng hệ thống in ấn
 5. Bài 5: Mô phỏng đường truyền dữ liệu
 6. Bài 6: Quản lý hàng đợi tại Trung tâm Dịch vụ Khách hàng
--- Ôn tập cuối chương ---
 7. Bài 4: Mô phỏng lịch sử trình duyệt web
 8. Bài 5: Kiểm tra chuỗi ngoặc ( ) đúng
 9. Bài 6: Mô phỏng hệ thống in
10. Bài 7: Mô phỏng đường truyền dữ liệu
11. Bài 8: Mô phỏng dịch vụ khách hàng
12. Bài 9: Tính giá trị biểu thức hậu tố
13. Bài 10: Kiểm tra tính hợp lệ của biểu thức trung tố
 0. Thoát
Chọn: 1
```
*(Nếu nhập sai lựa chọn, ví dụ `99`, chương trình in: `Lựa chọn không hợp lệ! Nhấn phím bất kỳ để chọn lại...`)*

---

## 2. `Bai1.cs` — Kiểm tra tính đúng đắn của biểu thức ngoặc `()`, `[]`, `{}`

### Cơ chế
Sử dụng `Stack<char>` để đẩy các dấu ngoặc mở `(`, `[`, `{` và đối chiếu khi gặp ngoặc đóng `)`, `]`, `}`. Các ký tự toán hạng/toán tử khác được bỏ qua. Nhấn `Enter` (chuỗi rỗng/khoảng trắng) để thoát.

### Ví dụ đầu vào & đầu ra
```text
=== BÀI 1: KIỂM TRA TÍNH ĐÚNG ĐẮN CỦA BIỂU THỨC ===

Nhập biểu thức (Enter để thoát): {[a + (b * c)] - d}
=> Biểu thức hợp lệ

Nhập biểu thức (Enter để thoát): ([a + b)]
=> Biểu thức không hợp lệ

Nhập biểu thức (Enter để thoát): ((a + b)
=> Biểu thức không hợp lệ

Nhập biểu thức (Enter để thoát): 

Nhấn phím bất kỳ để quay lại menu...
```

---

## 3. `Bai2.cs` — Mô phỏng lịch sử trình duyệt web (2 Stack)

### Cơ chế
Dùng `backStack` và `forwardStack` cùng biến `currentPage`. Khi truy cập trang mới (`Visit`), `forwardStack` sẽ bị xóa sạch (`Clear()`).

### Ví dụ đầu vào & đầu ra
```text
=== BÀI 2: MÔ PHỎNG LỊCH SỬ TRÌNH DUYỆT WEB ===
1. Truy cập trang mới
2. Quay lại (Back)
3. Tiến lên (Forward)
4. Hiển thị trang hiện tại và lịch sử
0. Thoát
Chọn: 1
Nhập URL: google.com
Đang truy cập: google.com

=== BÀI 2: MÔ PHỎNG LỊCH SỬ TRÌNH DUYỆT WEB ===
1. Truy cập trang mới
2. Quay lại (Back)
3. Tiến lên (Forward)
4. Hiển thị trang hiện tại và lịch sử
0. Thoát
Chọn: 1
Nhập URL: github.com
Đang truy cập: github.com

=== BÀI 2: MÔ PHỎNG LỊCH SỬ TRÌNH DUYỆT WEB ===
...
Chọn: 2
Quay lại: google.com

=== BÀI 2: MÔ PHỎNG LỊCH SỬ TRÌNH DUYỆT WEB ===
...
Chọn: 4
Trang hiện tại: google.com
Lịch sử Back   : (trống)
Lịch sử Forward: github.com

=== BÀI 2: MÔ PHỎNG LỊCH SỬ TRÌNH DUYỆT WEB ===
...
Chọn: 3
Tiến lên: github.com

=== BÀI 2: MÔ PHỎNG LỊCH SỬ TRÌNH DUYỆT WEB ===
...
Chọn: 0

Nhấn phím bất kỳ để quay lại menu...
```

---

## 4. `Bai3.cs` — Mô phỏng Function Call Stack

### Cơ chế
Khởi tạo khung gốc `Main` ở đáy `Stack<KhungNganXep>`. Cho phép gọi hàm thủ công (`Push`), trả về từ hàm (`Pop`, không cho phép `Pop` khung `Main`), xem ngăn xếp hiện tại, hoặc chạy demo đệ quy tính giai thừa `n!` (`1 <= n <= 15`).

### Ví dụ đầu vào & đầu ra (Chọn `4` — Demo đệ quy tính giai thừa với `n = 4`)
```text
=== BÀI 3: MÔ PHỎNG FUNCTION CALL STACK ===
1. Gọi hàm
2. Trả về từ hàm (kết thúc hàm)
3. Hiển thị Call Stack
4. Demo đệ quy tính giai thừa
0. Thoát
Chọn: 4
Nhập n (1-15): 4
-> Gọi hàm GiaiThua(n=4), sẽ trả về Main
-> Gọi hàm GiaiThua(n=3), sẽ trả về GiaiThua
-> Gọi hàm GiaiThua(n=2), sẽ trả về GiaiThua
-> Gọi hàm GiaiThua(n=1), sẽ trả về GiaiThua
=== CALL STACK (trên cùng là hàm đang chạy) ===
| GiaiThua(n=1)  -> trả về GiaiThua
| GiaiThua(n=2)  -> trả về GiaiThua
| GiaiThua(n=3)  -> trả về GiaiThua
| GiaiThua(n=4)  -> trả về Main
| Main()  -> trả về (hệ điều hành)
Độ sâu Stack: 5
GiaiThua(1) = 1
<- Hàm GiaiThua kết thúc, quay về GiaiThua
GiaiThua(2) = 2
<- Hàm GiaiThua kết thúc, quay về GiaiThua
GiaiThua(3) = 6
<- Hàm GiaiThua kết thúc, quay về GiaiThua
GiaiThua(4) = 24
<- Hàm GiaiThua kết thúc, quay về Main
Kết quả: 4! = 24
```

---

## 5. `Bai4.cs` — Mô phỏng hệ thống in ấn (Queue - FIFO)

### Cơ chế
Sử dụng `Queue<string>`, tự động tăng biến `soThuTu` (`#1`, `#2`, ...) mỗi khi thêm tài liệu (`Enqueue`) và xử lý theo thứ tự vào trước ra trước (`Dequeue`).

### Ví dụ đầu vào & đầu ra
```text
=== BÀI 4: MÔ PHỎNG HỆ THỐNG IN ẤN ===
1. Thêm yêu cầu in (Enqueue)
2. Xử lý yêu cầu in (Dequeue)
3. Hiển thị hàng đợi in
0. Thoát
Chọn: 1
Nhập tên tài liệu cần in: BaoCao_ThucTap.pdf
Đã thêm yêu cầu in: BaoCao_ThucTap.pdf

=== BÀI 4: MÔ PHỎNG HỆ THỐNG IN ẤN ===
...
Chọn: 1
Nhập tên tài liệu cần in: Slide_ThuyetTrinh.pptx
Đã thêm yêu cầu in: Slide_ThuyetTrinh.pptx

=== BÀI 4: MÔ PHỎNG HỆ THỐNG IN ẤN ===
...
Chọn: 3
Các yêu cầu đang chờ (2):
  1. #1 - BaoCao_ThucTap.pdf
  2. #2 - Slide_ThuyetTrinh.pptx

=== BÀI 4: MÔ PHỎNG HỆ THỐNG IN ẤN ===
...
Chọn: 2
Đang in: #1 - BaoCao_ThucTap.pdf
```

---

## 6. `Bai5.cs` — Mô phỏng đường truyền dữ liệu (Queue)

### Cơ chế
Sử dụng `Queue<GoiTin>` với `Id` tăng dần. Mặc định `cheDoLoi = false`. Khi bật chế độ lỗi/độ trễ (`Chọn: 4`), mỗi lần gửi có xác suất ngẫu nhiên 30% (`rnd.Next(100) < 30`) bị mất gói và mỗi lần nhận sẽ trễ khoảng 900ms (`3 x 300ms`).

### Ví dụ đầu vào & đầu ra
```text
=== BÀI 5: MÔ PHỎNG ĐƯỜNG TRUYỀN DỮ LIỆU ===
1. Gửi gói tin
2. Nhận gói tin
3. Hiển thị các gói tin đang chờ
4. Bật/tắt lỗi và độ trễ đường truyền (hiện: TẮT)
0. Thoát
Chọn: 1
Nhập dữ liệu gói tin (chuỗi hoặc số): Packet_Alpha
Đã gửi gói #1: Packet_Alpha

=== BÀI 5: MÔ PHỎNG ĐƯỜNG TRUYỀN DỮ LIỆU ===
...
Chọn: 4
Đã bật chế độ lỗi/độ trễ.

=== BÀI 5: MÔ PHỎNG ĐƯỜNG TRUYỀN DỮ LIỆU ===
...
Chọn: 1
Nhập dữ liệu gói tin (chuỗi hoặc số): Packet_Beta
Gói #2 bị mất trên đường truyền!   <-- (ví dụ trường hợp rơi vào 30% mất gói)

=== BÀI 5: MÔ PHỎNG ĐƯỜNG TRUYỀN DỮ LIỆU ===
...
Chọn: 2
Đang truyền...
Đã nhận gói #1: Packet_Alpha
```

---

## 7. `Bai6.cs` — Quản lý hàng đợi tại Trung tâm Dịch vụ Khách hàng

### Cơ chế
Dùng `Queue<KhachHang>` lưu số thứ tự, tên, loại dịch vụ (`1. Giao dịch`, `2. Tư vấn`, `3. Khiếu nại` — mặc định `1` nếu nhập không hợp lệ) và thời điểm đến (`DateTime.Now`). Khi phục vụ sẽ tính số giây khách đã chờ.

### Ví dụ đầu vào & đầu ra
```text
=== BÀI 6: QUẢN LÝ HÀNG ĐỢI TẠI TRUNG TÂM DỊCH VỤ KHÁCH HÀNG ===
1. Khách hàng đến (Enqueue)
2. Phục vụ khách hàng (Dequeue)
3. Hiển thị trạng thái hàng đợi
0. Thoát
Chọn: 1
Tên khách hàng: Nguyen Van A
Loại dịch vụ: 1. Giao dịch  2. Tư vấn  3. Khiếu nại
Chọn (mặc định 1): 2
Khách Nguyen Van A nhận số 1. Phía trước còn 0 khách.

=== BÀI 6: QUẢN LÝ HÀNG ĐỢI TẠI TRUNG TÂM DỊCH VỤ KHÁCH HÀNG ===
...
Chọn: 1
Tên khách hàng: Tran Thi B
Loại dịch vụ: 1. Giao dịch  2. Tư vấn  3. Khiếu nại
Chọn (mặc định 1): 1
Khách Tran Thi B nhận số 2. Phía trước còn 1 khách.

=== BÀI 6: QUẢN LÝ HÀNG ĐỢI TẠI TRUNG TÂM DỊCH VỤ KHÁCH HÀNG ===
...
Chọn: 3
Trạng thái hàng đợi: 2 khách đang chờ.
  1. Số 1 - Nguyen Van A | Tư vấn | đến lúc 13:05:10
  2. Số 2 - Tran Thi B | Giao dịch | đến lúc 13:05:18

=== BÀI 6: QUẢN LÝ HÀNG ĐỢI TẠI TRUNG TÂM DỊCH VỤ KHÁCH HÀNG ===
...
Chọn: 2
Đang phục vụ: số 1 - Nguyen Van A (Tư vấn), đã chờ 12 giây.
```

---

## 8. `TH04.cs` — Ôn tập Bài 4: Mô phỏng lịch sử trình duyệt

### Cơ chế
Giống `Bai2.cs` về thao tác `Visit`, `Back`, `Forward`, nhưng lựa chọn `4` (`ShowCurrentPage`) chỉ hiển thị trang hiện tại mà không in danh sách `backStack` và `forwardStack`.

### Ví dụ đầu vào & đầu ra
```text
=== MÔ PHỎNG LỊCH SỬ TRÌNH DUYỆT ===
1. Truy cập trang mới
2. Quay lại
3. Tiến lên
4. Hiển thị trang hiện tại
0. Thoát
Chọn: 1
Nhập URL: vnexpress.net
Đang truy cập: vnexpress.net

=== MÔ PHỎNG LỊCH SỬ TRÌNH DUYỆT ===
...
Chọn: 4
Trang hiện tại: vnexpress.net

=== MÔ PHỎNG LỊCH SỬ TRÌNH DUYỆT ===
...
Chọn: 2
Không thể quay lại!
```

---

## 9. `TH05.cs` — Ôn tập Bài 5: Kiểm tra chuỗi ngoặc `( )` đúng

### Cơ chế
Chỉ chấp nhận chuỗi gồm hai ký tự `(` và `)`. Nếu gặp bất kỳ ký tự nào khác (kể cả chữ cái, số hoặc `[]`, `{}`), hàm `KiemTraXau` trả về `false` (`=> Xâu sai`).

### Ví dụ đầu vào & đầu ra
```text
=== BÀI 5: KIỂM TRA CHUỖI NGOẶC ( ) ĐÚNG ===
Ví dụ đúng: (())()(()) | Ví dụ sai: (()))(

Nhập chuỗi chỉ gồm ( và ) (Enter để thoát): (())()(())
=> Xâu đúng

Nhập chuỗi chỉ gồm ( và ) (Enter để thoát): (()))(
=> Xâu sai

Nhập chuỗi chỉ gồm ( và ) (Enter để thoát): (a+b)
=> Xâu sai

Nhập chuỗi chỉ gồm ( và ) (Enter để thoát): 

Nhấn phím bất kỳ để quay lại menu...
```

---

## 10. `TH06.cs` — Ôn tập Bài 6: Mô phỏng hệ thống in

### Cơ chế
Tương tự `Bai4.cs` nhưng lưu trực tiếp tên tài liệu vào `Queue<string>` mà không gắn tiền tố `#1`, `#2`...

### Ví dụ đầu vào & đầu ra
```text
=== BÀI 6: MÔ PHỎNG HỆ THỐNG IN ===
1. Thêm yêu cầu in
2. Xử lý yêu cầu in
3. Hiển thị danh sách hàng đợi
0. Thoát
Chọn: 1
Nhập tên tài liệu: DeThi_CTDL.docx
Đã thêm vào hàng đợi: DeThi_CTDL.docx

=== BÀI 6: MÔ PHỎNG HỆ THỐNG IN ===
...
Chọn: 1
Nhập tên tài liệu: DanhSachLop.xlsx
Đã thêm vào hàng đợi: DanhSachLop.xlsx

=== BÀI 6: MÔ PHỎNG HỆ THỐNG IN ===
...
Chọn: 3
Danh sách yêu cầu in còn lại:
  1. DeThi_CTDL.docx
  2. DanhSachLop.xlsx

=== BÀI 6: MÔ PHỎNG HỆ THỐNG IN ===
...
Chọn: 2
Đang in: DeThi_CTDL.docx
```

---

## 11. Lưu ý về `TH07.cs` – `TH10.cs`
Các tệp `TH07.cs`, `TH08.cs`, `TH09.cs` và `TH10.cs` có khai báo trong menu của `Program.cs` (mục `10` đến `13`), tuy nhiên chưa được cung cấp mã nguồn trong phiên làm việc này nên chưa có ví dụ chạy chi tiết.