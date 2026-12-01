# Phân tích và thiết kế: Hệ thống bảng doanh số nhân viên TGDĐ

Sinh viên thực hiện: **Đỗ Hoàng Sơn**  
Mã sinh viên: **PTIT-HCM-066**  
Môn học: **[IT301A-KS25] Cấu trúc dữ liệu & giải thuật**  
Buổi học: **Buổi 3 (Session 02 - Thực hành CLI)**  

---

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1 (2 cách xem)** | Lựa chọn menu phụ (`str`: `"1"` hoặc `"2"`) | `1`: Danh sách nhân viên theo thứ tự bảng gốc có đánh số thứ tự (`1. NV01 \| ...`)<br>`2`: Danh sách xếp hạng doanh số giảm dần (bằng nhau giữ nguyên thứ tự gốc) | - Bảng rỗng: `Chưa có nhân viên nào.`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |
| **2 (2 thao tác)** | Lựa chọn menu phụ (`"1"`/`"2"`); Mã nhân viên (`str`); Doanh số đơn mới (`str`, số nguyên dương) | `1`: `Đã cập nhật: <MÃ> \| <Tên> \| <Doanh số> triệu`<br>`2`: `Đã xóa <MÃ> - <Tên>. Còn <k> nhân viên.` | - Không tìm thấy mã: `Lỗi: Không có nhân viên <MÃ>`<br>- Doanh số không phải số nguyên dương (`0`, âm, chữ, số thực): `Lỗi: Doanh số phải là số nguyên dương`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |
| **3 (Cao/Thấp nhất)** | Không nhập tham số thêm (chọn `"3"` ở menu chính) | Hai dòng:<br>`Cao nhất: <MÃ> \| <Tên> \| <Doanh số> triệu`<br>`Thấp nhất: <MÃ> \| <Tên> \| <Doanh số> triệu` | - Bảng rỗng: `Chưa có nhân viên nào.`<br>- Doanh số bằng nhau: lấy người đứng trước trong bảng |
| **4 (2 thống kê)** | Lựa chọn menu phụ (`"1"`/`"2"`); Nếu chọn `1` nhập thêm ngưỡng KPI (`str`, số nguyên dương) | `1`: `Đạt KPI <ngưỡng> triệu: <đạt>/<tổng> nhân viên.`<br>`2`: `Doanh số trung bình: <xx,x> triệu.` (dấu phẩy thập phân) | - Bảng rỗng: `Chưa có nhân viên nào.` (không chia cho 0)<br>- Ngưỡng KPI sai: `Lỗi: Ngưỡng KPI phải là số nguyên dương`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |
| **Menu chính, menu phụ** | Chuỗi nhập từ bàn phím (`str`, `input().strip()`) | Điều hướng tới đúng chức năng (`1`–`4`) hoặc thoát (`5`: `Đã chốt bảng doanh số. Tạm biệt!`) | - Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |

---

## 2. Luồng chương trình

Chương trình chạy theo vòng lặp vô hạn `while True` tại hàm `main()` cho tới khi người dùng chọn `5`:

```plaintext
Bước 1: Khởi tạo danh sách nhân viên mẫu `staff = make_staff()`.
Bước 2: Lặp:
    2.1. Gọi `show_menu()` in 5 lựa chọn chính.
    2.2. Đọc lựa chọn `choice = input("Chọn chức năng (1-5): ").strip()`.
    2.3. Rẽ nhánh:
         - Nếu choice == "1": Gọi `view_menu(staff)`:
             + Kiểm tra nếu `staff` rỗng -> in "Chưa có nhân viên nào.", quay lại menu chính.
             + Ngược lại hỏi menu phụ `1`/`2`.
         - Nếu choice == "2": Gọi `update_menu(staff)`:
             + Hỏi menu phụ `1` (cộng doanh số) hoặc `2` (xóa nhân viên).
             + Bắt ngoại lệ `ValueError` từ các hàm nghiệp vụ để in `Lỗi: ...` mà không sập chương trình.
         - Nếu choice == "3":
             + Nếu `staff` rỗng -> in "Chưa có nhân viên nào."
             + Ngược lại gọi `best_and_worst(staff)` và in hai dòng Cao nhất, Thấp nhất.
         - Nếu choice == "4": Gọi `stats_menu(staff)`:
             + Kiểm tra nếu `staff` rỗng -> in "Chưa có nhân viên nào.", quay lại menu chính.
             + Ngược lại hỏi menu phụ `1` (đếm KPI) hoặc `2` (doanh số trung bình, thay `.` bằng `,`).
         - Nếu choice == "5": In "Đã chốt bảng doanh số. Tạm biệt!" và `break` thoát vòng lặp.
         - Khác: In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

---

## 3. Xếp hạng: `sort()` hay `sorted()`

- **So sánh:**
  - `list.sort()`: Sắp xếp **tại chỗ (in-place)**, trực tiếp làm thay đổi thứ tự các phần tử trong danh sách `staff` ban đầu; bộ nhớ phụ xấp xỉ $O(n)$ (Timsort). Nếu dùng `staff.sort(...)` thì thứ tự chấm công gốc của nhân viên sẽ bị phá hỏng.
  - `sorted(staff, key=lambda emp: emp[2], reverse=True)`: Tạo và trả về một **list mới** đã sắp xếp, **giữ nguyên hoàn toàn** thứ tự của danh sách `staff` gốc; bộ nhớ phụ là $O(n)$. Ngoài ra, thuật toán Timsort trong Python có tính chất **ổn định (stable sort)** nên khi hai nhân viên có cùng doanh số (ví dụ `NV02` và `NV04` cùng 95 triệu), thứ tự đứng trước/sau ban đầu của họ được bảo toàn chính xác.
- **Lựa chọn:** Chọn **`sorted()`** vì yêu cầu bắt buộc của nghiệp vụ là không được làm thay đổi thứ tự của bảng gốc (dùng để chấm công) và cần tính ổn định (stable) khi doanh số bằng nhau.

---

## 4. Cao nhất và thấp nhất trong một lượt

Để tìm người có doanh số cao nhất và thấp nhất, ta khởi tạo `best = staff[0]`, `worst = staff[0]` rồi duyệt qua từng phần tử từ `staff[1:]`:
- Nếu `emp[2] > best[2]` (dùng dấu `>`, không dùng `>=` để giữ người đứng trước khi bằng nhau) thì `best = emp`.
- Nếu `emp[2] < worst[2]` (dùng dấu `<`, không dùng `<=` để giữ người đứng trước khi bằng nhau) thì `worst = emp`.

| Cách | Big-O thời gian | Bộ nhớ phụ | Nhận xét với chuỗi 100.000+ nhân viên |
|---|---|:---:|---|
| **Một lượt duyệt** | $O(n)$ | $O(1)$ | Chỉ duyệt đúng 1 lần qua danh sách, không tốn bộ nhớ cấp phát thêm, chạy dưới vài mili-giây |
| **Sắp xếp rồi lấy đầu, cuối** | $O(n \log n)$ | $O(n)$ | Chậm hơn gấp nhiều lần (với $n = 200.000$, $\log_2 n \approx 18$) và tốn bộ nhớ tạo bản sao |
