# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang
với 7 đơn và 3 đơn mỗi trang 7 // 3 bằng 2 (chia lấy phần nguyên, bỏ phần dư 1 của trang số 3) vì vật nên kết quả ra bằng 2 trang và mất đi đơn số 1.

| Số đơn | n_orders // size | Số trang đúng |
|--------|------------------|---------------|
| 6      | 6 // 3 = 2       | 2             |
| 7      | 7 // 3 = 2 dư 1  | 3             |
| 0      | 0 // 3 = 0       | 0             |


Công thức làm tròn lên: (n_orders + size - 1) // size

| Số đơn | (n_orders + size - 1) // size | Số trang đúng |
|--------|-------------------------------|---------------|
| 6      | (6 + 3 - 1) // 3 = 8 // 3 = 2 | 2             |
| 7      | (7 + 3 - 1) // 3 = 9 // 3 = 3 | 3             |
| 0      | (0 + 3 - 1) // 3 = 2 // 3 = 0 | 0             |


## 2. start của trang 1 và công thức đúng

Với trang 1 (page = 1, size = 3), mã hiện tại tính start = 1 * 3 = 3, nên cắt từ vị trí 3 (lấy DH8004, DH8003, DH8002) và bỏ qua 3 đơn mới nhất.

Đơn mới nhất nằm ở vị trí 0 trong newest_first (newest_first[0]).

Sửa công thức: vì số trang tính từ 1 nên trang 1 ứng với 0 đơn đã đi qua; công thức vị trí phải dùng 
(page - 1) * size.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

Khi page = 0, code cũ tính start = 0 * 3 = 0 nên cắt newest_first[0:3], vô tình trả về 3 đơn mới nhất (DH8007, DH8006, DH8005).

Điều kiện cần kiểm tra trước khi lấy đơn: nếu size <= 0, len(orders) == 0, page < 1 hoặc page > total_pages(len(orders), size) thì trả về list rỗng [].

## 4. Bộ nhớ phụ của orders[::-1]

Với khách có 50.000 đơn, lát cắt orders[::-1] tạo thêm một list mới gồm 50.000 phần tử.Bộ nhớ phụ của get_page hiện tại là $O(n)$ (với $n$ là tổng số đơn hàng).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

Với danh sách orders có độ dài $n$ (xếp từ cũ đến mới, chỉ số từ 0 đến $n - 1$), đơn mới nhất của trang page nằm ở vị trí: newest_idx = (n - 1) - (page - 1) * size.

Từ newest_idx, duyệt lùi tối đa size phần tử đến chỉ số oldest_idx = max(0, newest_idx - size + 1) để tạo list kết quả.

Chạy tay với trang 2 (7 đơn từ DH8001 đến DH8007, size = 3): newest_idx = (7 - 1) - (2 - 1) * 3 = 3; oldest_idx = max(0, 3 - 3 + 1) = 1.

| Lượt | i | Đơn thêm vào kết quả |
|------|---|----------------------|
| 1    | 3 | DH8004               |
| 2    | 2 | DH8003               |
| 3    | 1 | DH8002               |


## 6. Bảng độ phức tạp

|               | Thời gian | Bộ nhớ phụ |
|---------------|-----------|------------|
| Trước khi sửa | O(n)      | O(n)       |
| Sau khi sửa   | O(size)   | O(size)    |
