# Buoi03_Stack_Queue

Project C# console (.NET Framework 4.8) minh họa cấu trúc dữ liệu **Stack** và **Queue** thông qua các bài toán ứng dụng thực tế.

## Cấu trúc project

| File | Mô tả |
|---|---|
| `Program.cs` | Menu chính, điều hướng tới các bài |
| `Bai1.cs` | Kiểm tra tính đúng đắn của biểu thức (dấu ngoặc `()[]{}`) — dùng `Stack<char>` |
| `Bai2.cs` | Mô phỏng lịch sử trình duyệt web (Back/Forward) — dùng 2 `Stack<string>` |
| `Bai3.cs` | Mô phỏng Function Call Stack, demo đệ quy tính giai thừa — dùng `Stack<KhungNganXep>` |
| `Bai4.cs` | Mô phỏng hệ thống in ấn (FIFO) — dùng `Queue<string>` |
| `Bai5.cs` | Mô phỏng đường truyền dữ liệu, có tùy chọn độ trễ/mất gói — dùng `Queue<GoiTin>` |
| `Bai6.cs` | Quản lý hàng đợi khách hàng (ngân hàng) — dùng `Queue<KhachHang>` |
| `TH04.cs` – `TH10.cs` | Bài ôn tập cuối chương, biến thể rút gọn của Bài 2, 1, 4, 5, 6, cộng thêm: tính biểu thức hậu tố (`TH09`) và kiểm tra biểu thức trung tố hợp lệ (`TH10`) |
| `Buoi03_Stack_Queue.csproj` | Target `net48`, OutputType `Exe` |
| `Buoi03_Stack_Queue.sln` | Solution Visual Studio 2022 |

## Menu chương trình

```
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
```

## Yêu cầu & cách chạy

- Visual Studio 2022 (hoặc mới hơn) với workload ".NET desktop development"
- .NET Framework 4.8 Developer Pack

```bash
# Mở Buoi03_Stack_Queue.sln bằng Visual Studio, nhấn F5
# hoặc build bằng dòng lệnh:
msbuild Buoi03_Stack_Queue.sln /p:Configuration=Debug
Buoi03_Stack_Queue\bin\Debug\Buoi03_Stack_Queue.exe
```

Vì target là `net48` (.NET Framework, không phải .NET Core/5+), nên cần chạy trên Windows có Visual Studio; `dotnet run` không build được project này.
