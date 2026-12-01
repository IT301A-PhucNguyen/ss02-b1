# Phân tích lỗi phân trang lịch sử đơn mua

## 1. Số trang bị thiếu

Với 7 đơn, mỗi trang 3 đơn thì `7 // 3 = 2`. Phép `//` làm tròn xuống nên trang cuối (chỉ còn 1 đơn) bị bỏ mất, đó là lý do DH8001 không xem được.

Muốn làm tròn lên mà vẫn dùng số nguyên thì cộng thêm `size - 1` trước khi chia:

`số trang = (n_orders + size - 1) // size`

Thử với size = 3:

| Số đơn | Tính | Kết quả |
|---|---|---|
| 6 | (6 + 2) // 3 | 2 |
| 7 | (7 + 2) // 3 | 3 |
| 0 | (0 + 2) // 3 | 0 |

Cả ba đều đúng.

## 2. Trang 1 bị lệch

Code cũ tính `start = page * size`, nên trang 1 có `start = 1 * 3 = 3`.

Trong `newest_first`, đơn mới nhất (DH8007) nằm ở vị trí 0. Bắt đầu từ vị trí 3 nghĩa là đã nhảy qua cả trang 1, nên màn hình hiện DH8004 trở đi.

Nguyên nhân là trang đánh số từ 1 nhưng công thức lại dùng `page`. Số đơn đã đi qua trước trang 1 là 0, nên phải dùng `page - 1`:

`start = (page - 1) * size`

## 3. Trang 0 hiện ra 3 đơn

Với `page = 0` thì `start = 0 * 3 = 0`, tức là lấy đúng 3 đơn đầu, giống hệt trang 1. Vì vậy cần kiểm tra trước khi lấy đơn: nếu `page < 1` hoặc `page` lớn hơn số trang thì trả về list rỗng.

## 4. Tốn bộ nhớ

`orders[::-1]` tạo ra một list mới có đủ n phần tử. Khách có 50.000 đơn thì mỗi lần vuốt trang phải tạo thêm 50.000 phần tử, dù chỉ cần xem 3 đơn.

Vậy bộ nhớ phụ của `get_page` cũ là O(n).

## 5. Cách viết lại

Ý tưởng là không đảo cả list mà chỉ tính đúng vị trí cần lấy rồi đi ngược từ đó.

Gọi n là `len(orders)`:

- Đơn mới nhất của trang `page` nằm ở vị trí `n - 1 - (page - 1) * size`.
- Đơn cũ nhất của trang nằm ở vị trí `max(n - page * size, 0)`. Dùng `max` vì trang cuối có thể không đủ đơn.
- Đi lùi từ vị trí mới nhất về vị trí cũ nhất bằng `range(newest, oldest - 1, -1)`. Cách này chỉ tạo list đúng `size` phần tử.

**Chạy tay trang 2** (n = 7, size = 3):

- Số trang là 3, trang 2 hợp lệ.
- Vị trí mới nhất = 7 - 1 - 1 * 3 = 3, tức `orders[3]` = DH8004.
- Vị trí cũ nhất = max(7 - 2 * 3, 0) = 1, tức `orders[1]` = DH8002.
- Đi từ 3 xuống 1 được `['DH8004', 'DH8003', 'DH8002']`, khớp kết quả đúng.

Thử thêm trang 3: vị trí mới nhất = 7 - 1 - 2 * 3 = 0, vị trí cũ nhất = max(7 - 9, 0) = 0, ra `['DH8001']`, cũng đúng.

## 6. So sánh trước và sau khi sửa

| `get_page` | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |

Mỗi trang thường chỉ vài chục đơn, nên bản mới gần như không phụ thuộc số đơn của khách. Còn `total_pages` chỉ có vài phép tính nên là O(1).
