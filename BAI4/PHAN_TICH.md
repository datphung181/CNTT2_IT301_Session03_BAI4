# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Lựa chọn menu phụ (`str`: `"1"` hoặc `"2"`) | `1`: in danh sách theo thứ tự bảng (`STT. Mã \| Họ tên \| Doanh số triệu`). `2`: in danh sách xếp hạng doanh số giảm dần. | Bảng rỗng: `Chưa có nhân viên nào.` Doanh số bằng nhau: giữ thứ tự trong bảng. Chọn sai: `Lựa chọn không hợp lệ.` |
| 2 (2 thao tác) | Lựa chọn menu phụ (`str`: `"1"` hoặc `"2"`); mã nhân viên (`str`); doanh số đơn mới (`str`, kiểm tra thành `int > 0` nếu chọn `1`) | `1`: `Đã cập nhật: <Mã> \| <Họ tên> \| <Doanh số mới> triệu`. `2`: `Đã xóa <Mã> - <Họ tên>. Còn <số lượng> nhân viên.` | Mã không tồn tại: `Lỗi: Không có nhân viên <MÃ>`. Doanh số sai: `Lỗi: Doanh số phải là số nguyên dương` (bảng giữ nguyên). Chọn menu phụ sai: `Lựa chọn không hợp lệ.` |
| 3 | Không có dữ liệu nhập thêm | `Cao nhất: <Mã> \| <Họ tên> \| <Doanh số> triệu` và `Thấp nhất: <Mã> \| <Họ tên> \| <Doanh số> triệu` | Bằng nhau: lấy người đứng trước trong bảng. Bảng rỗng: `Chưa có nhân viên nào.` |
| 4 (2 thống kê) | Lựa chọn menu phụ (`str`: `"1"` hoặc `"2"`); ngưỡng KPI (`str`, kiểm tra thành `int > 0` nếu chọn `1`) | `1`: `Đạt KPI <ngưỡng> triệu: <đạt>/<tổng> nhân viên.` (tính `>=` ngưỡng). `2`: `Doanh số trung bình: <trung bình> triệu.` (1 chữ số thập phân, dùng dấu phẩy). | Ngưỡng sai: `Lỗi: Ngưỡng KPI phải là số nguyên dương`. Bảng rỗng: `Chưa có nhân viên nào.` (không chia cho 0). Chọn menu phụ sai: `Lựa chọn không hợp lệ.` |
| Menu chính, menu phụ | Menu chính: `str` (`"1"`..`"5"`). Menu phụ: `str` (`"1"` hoặc `"2"`). | Điều hướng đến chức năng tương ứng; chọn `"5"` in `Đã chốt bảng doanh số. Tạm biệt!` và thoát. | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` Menu phụ sai: `Lựa chọn không hợp lệ.` Chương trình tiếp tục lặp, không dừng vì lỗi. |

## 2. Luồng chương trình

1. Khởi tạo danh sách `staff = make_staff()`.
2. Lặp vô hạn `while True`:
   - In menu chính (`show_menu()`) và đọc `choice`.
   - Nếu `choice == "1"`: kiểm tra `staff` rỗng (in `Chưa có nhân viên nào.` và quay lại menu chính); ngược lại hiện menu phụ chọn xem theo bảng hoặc xem xếp hạng (`ranking(staff)`).
   - Nếu `choice == "2"`: hiện menu phụ; chọn `"1"` thì nhập mã và doanh số, gọi `add_sales()`, bắt `ValueError` in `Lỗi: ...`; chọn `"2"` thì nhập mã, gọi `remove_staff()`, bắt `ValueError` in `Lỗi: ...`; chọn khác thì báo `Lựa chọn không hợp lệ.`
   - Nếu `choice == "3"`: gọi `best_and_worst(staff)`; nếu `(None, None)` thì in `Chưa có nhân viên nào.`, ngược lại in dòng `Cao nhất: ...` và `Thấp nhất: ...`.
   - Nếu `choice == "4"`: kiểm tra `staff` rỗng (in `Chưa có nhân viên nào.` và quay lại menu chính); ngược lại hiện menu phụ: chọn `"1"` thì nhập ngưỡng, gọi `count_kpi()`, bắt `ValueError` in `Lỗi: ...`; chọn `"2"` thì gọi `average_sales()` và định dạng 1 chữ số thập phân với dấu phẩy.
   - Nếu `choice == "5"`: in `Đã chốt bảng doanh số. Tạm biệt!` và `break` để kết thúc.
   - Các trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`

## 3. Xếp hạng: sort() hay sorted()

- `sort()` sắp xếp trực tiếp trên list gốc (in-place), trả về `None`, làm thay đổi thứ tự các nhân viên trong `staff` (bộ nhớ phụ ít hơn vì không tạo list kết quả mới, Timsort dùng tối đa $O(n)$ bộ nhớ tạm).
- `sorted()` tạo và trả về một list mới đã sắp xếp, **giữ nguyên thứ tự của list `staff` gốc**; tốn $O(n)$ bộ nhớ phụ cho list kết quả mới.
- **Chọn `sorted()`** (`sorted(staff, key=lambda person: person[2], reverse=True)`) vì bảng gốc dùng để chấm công nên không được phép thay đổi thứ tự khi xem xếp hạng. Ngoài ra, `sorted()` trong Python dùng thuật toán Timsort có tính ổn định (stable), nên khi doanh số bằng nhau thì nhân viên đứng trước trong bảng gốc vẫn đứng trước khi xếp hạng.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | $O(n)$ | $O(1)$ |
| Sắp xếp rồi lấy đầu, cuối | $O(n \log n)$ | $O(n)$ |

- Cách duyệt một lượt chỉ cần 2 biến `best` và `worst` khởi tạo bằng `staff[0]`, sau đó duyệt qua từng phần tử, chỉ cập nhật khi gặp doanh số lớn hơn hẳn (`>`) hoặc nhỏ hơn hẳn (`<`). Nhờ vậy không cần sắp xếp, xử lý nhanh $O(n)$ cho dữ liệu lớn (hàng trăm nghìn nhân viên), không tốn thêm mảng phụ ($O(1)$) và giữ đúng người đứng trước khi bằng nhau.
