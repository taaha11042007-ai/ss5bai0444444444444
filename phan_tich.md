# Phân tích và thiết kế: tiền điện bậc thang

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem tất cả tiền điện | Lựa chọn menu phụ (chuỗi `"1"`), danh sách hộ (list) | Mã hộ, tên chủ hộ, số kWh tiêu thụ và tiền điện | Menu phụ sai: `Lựa chọn không hợp lệ.` |
| Xem chi tiết từng bậc | Lựa chọn menu phụ `"2"`, mã khách hàng (chuỗi) | Tiền điện của từng bậc theo thứ tự | Không có điện: `Tháng này không dùng điện.`; không có khách hàng: `Lỗi: Không có khách hàng <MÃ>` |
| Ghi chỉ số mới | Mã khách hàng (chuỗi), chỉ số mới (chuỗi số nguyên) | `Đã ghi <mã>: <kWh> kWh, <tiền>.` | `Lỗi: Không có khách hàng <MÃ>`; `Lỗi: Chỉ số phải là số nguyên không âm`; `Lỗi: Chỉ số mới không được nhỏ hơn chỉ số cũ (<cũ>)` |
| Tổng tiền cả tổ | Danh sách hộ, bảng giá TIERS | `Tổng tiền điện cả tổ: <tiền>` | Danh sách rỗng có tổng tiền là `0đ` |
| Hộ dùng nhiều điện nhất | Danh sách hộ (list) | `Dùng nhiều nhất: <mã> - <tên> (<kWh> kWh)` | Danh sách rỗng trả về `None` |
| Thoát | Lựa chọn `"5"` | `Đã chốt sổ ghi điện. Tạm biệt!` | Không có |
| Menu chính | Lựa chọn chức năng (chuỗi) | Thực hiện chức năng tương ứng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách khách hàng bằng `make_customers()`.
2. Hiển thị menu chính gồm 5 chức năng.
3. Nhận lựa chọn của người dùng:
   - Nếu chọn 1: hiển thị menu phụ.
     - Chọn 1: duyệt danh sách hộ bằng đệ quy, tính số kWh bằng `usage()`, tính tiền bằng `bill()` rồi in kết quả.
     - Chọn 2: tìm hộ theo mã khách hàng, tính chi tiết bằng `breakdown()` rồi in từng bậc. Nếu không dùng điện thì in thông báo tương ứng.
     - Lựa chọn khác: in `Lựa chọn không hợp lệ.`
   - Nếu chọn 2: nhận mã khách hàng và chỉ số mới, gọi `update_reading()`. Nếu hợp lệ, tính lại số kWh và tiền điện rồi in kết quả. Nếu lỗi, in `Lỗi: <thông báo>`.
   - Nếu chọn 3: gọi `total_bill()` và in tổng tiền điện cả tổ.
   - Nếu chọn 4: gọi `top_user()` và in hộ dùng nhiều điện nhất.
   - Nếu chọn 5: in thông báo kết thúc và thoát chương trình.
   - Nếu lựa chọn không thuộc 1 đến 5: in thông báo menu chính không hợp lệ.
4. Quay lại menu chính sau khi hoàn thành mỗi thao tác, trừ khi người dùng chọn thoát.

## 3. Bốn hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `bill(kwh, tiers)` | kWh nhỏ hơn hoặc bằng 0, hoặc không còn bậc giá thì trả về 0. | Lấy lượng điện tính ở bậc hiện tại, nhân với đơn giá rồi cộng kết quả gọi `bill()` với phần kWh còn lại và các bậc tiếp theo. | Mỗi lần gọi bỏ đi một bậc trong danh sách `tiers`. Khi hết bậc hoặc hết kWh, hàm trả về. |
| `breakdown(kwh, tiers, level)` | kWh nhỏ hơn hoặc bằng 0, hoặc không còn bậc giá thì trả về danh sách rỗng. | Tạo bộ `(level, số kWh, tiền)` của bậc hiện tại, sau đó nối với kết quả `breakdown()` của phần kWh còn lại và các bậc tiếp theo. | Mỗi lần gọi bỏ đi một bậc. Khi hết kWh hoặc hết bậc, hàm trả về danh sách rỗng. |
| `total_bill(customers, tiers)` | Danh sách khách hàng rỗng thì trả về 0. | Tính tiền hộ đầu tiên bằng `bill()`, sau đó cộng với `total_bill()` của danh sách còn lại. | Mỗi lần gọi bỏ đi hộ đầu tiên. Khi danh sách rỗng, hàm trả về 0. |
| `top_user(customers)` | Danh sách rỗng trả về `None`; danh sách chỉ có một hộ trả về chính hộ đó. | Tìm hộ dùng nhiều điện nhất trong phần danh sách còn lại bằng `top_user()`, sau đó so sánh với hộ đầu tiên. Nếu bằng nhau thì chọn hộ đầu tiên. | Mỗi lần gọi giảm danh sách đi một hộ. Khi chỉ còn một hộ, hàm trả về hộ đó và các tầng trước lần lượt so sánh để tìm kết quả. |

### Chạy tay `bill(230, TIERS)`

Bảng giá:

- Bậc 1: 50 kWh × 1.893đ.
- Bậc 2: 50 kWh × 1.956đ.
- Bậc 3: 100 kWh × 2.271đ.
- Bậc 4: 100 kWh × 2.860đ.
- Bậc 5: 100 kWh × 3.197đ.
- Bậc 6: Không giới hạn, 3.302đ/kWh.

| Tầng | kWh còn lại | Bậc | kWh tính ở bậc | Tiền bậc |
|---|---:|---:|---:|---:|
| 1 | 230 | 1 | 50 | 94.650đ |
| 2 | 180 | 2 | 50 | 97.800đ |
| 3 | 130 | 3 | 100 | 227.100đ |
| 4 | 30 | 4 | 30 | 85.800đ |
| 5 | 0 | Không còn | 0 | 0đ |

Tổng tiền điện:

\[
50 \times 1893 + 50 \times 1956 + 100 \times 2271 + 30 \times 2860
\]

\[
= 94.650 + 97.800 + 227.100 + 85.800
\]

\[
= 505.350\text{đ}
\]

Kết quả: `bill(230, TIERS) = 505350`.

## 4. Độ sâu đệ quy

### Hàm `bill`

Độ sâu đệ quy phụ thuộc vào **số bậc giá được sử dụng**, không phụ thuộc trực tiếp vào số kWh.

Mỗi lần gọi hàm xử lý một bậc và chuyển sang danh sách bậc còn lại. Với bảng giá hiện tại có 6 bậc nên số tầng đệ quy tối đa khoảng 6 tầng.

Ví dụ:
- 40 kWh chỉ cần xử lý bậc 1.
- 230 kWh cần xử lý 4 bậc.
- 100.000 kWh vẫn chỉ cần đi qua tối đa 6 bậc, vì bậc cuối không giới hạn.

### Hàm `breakdown`

Độ sâu đệ quy phụ thuộc vào số bậc được sử dụng. Mỗi lần gọi xử lý một bậc rồi chuyển sang bậc tiếp theo. Với bảng giá hiện tại, tối đa khoảng 6 tầng.

### Hàm `total_bill`

Độ sâu đệ quy phụ thuộc vào **số lượng hộ khách hàng**.

Mỗi lần gọi xử lý một hộ rồi gọi lại hàm với danh sách còn lại.

- 4 hộ: khoảng 4 tầng.
- 400 hộ: khoảng 400 tầng.
- 2.000 hộ: khoảng 2.000 tầng.

Python có giới hạn độ sâu đệ quy mặc định thường khoảng 1.000 tầng. Vì vậy, nếu tổ có 2.000 hộ, `total_bill()` có thể gặp lỗi `RecursionError` do vượt giới hạn đệ quy.

### Hàm `top_user`

Độ sâu đệ quy cũng phụ thuộc vào số lượng hộ khách hàng. Mỗi lần gọi xử lý phần danh sách còn lại cho đến khi chỉ còn một hộ.

Nếu có 2.000 hộ, hàm có thể gặp vấn đề giới hạn độ sâu đệ quy tương tự `total_bill()`.

### Kết luận

- `bill` và `breakdown`: độ sâu phụ thuộc vào số bậc giá, không phụ thuộc trực tiếp vào số kWh.
- `total_bill` và `top_user`: độ sâu phụ thuộc vào số lượng hộ.
- Với 2.000 hộ, hai hàm xử lý danh sách có thể vượt giới hạn đệ quy mặc định của Python.
- Các hàm tính toán không sử dụng vòng lặp và không làm thay đổi dữ liệu khách hàng.
