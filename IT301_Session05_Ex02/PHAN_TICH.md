# Phân tích lỗi: nhật ký chuyến đi và mô phỏng mảng động

## 1. Các lần mở rộng khi mô phỏng 10 lần append

| Lần append thứ | size trước khi ghi | capacity cũ sang mới | Số tham chiếu phải chép |
|---|---|---|---|
| 2 | 1 | 1 sang 2 | 1 |
| 3 | 2 | 2 sang 4 | 2 |
| 5 | 4 | 4 sang 8 | 4 |
| 9 | 8 | 8 sang 16 | 8 |

Dòng đếm sai: copies += 1 chỉ đếm số lần mở rộng (4 lần), đúng phải là copies += size để đếm số phần tử được chép (1 + 2 + 4 + 8 = 15).

## 2. Tổng số tham chiếu đã chép với n = 2^k; O(1) khấu hao
- Với n = 2^k, mỗi lần đầy lại nhân đôi sức chứa nên tổng số lần chép là 1 + 2 + 4 + ... + 2^(k - 1) = n - 1.
- Vì n lần thêm mới chỉ tốn thêm chưa tới n lần chép, tính trung bình mỗi lần append chỉ mất chi phí cố định, gọi là O(1) khấu hao.

## 3. Chi phí của log = log + [event]
- Mỗi lần cộng list, Python tạo một list mới rồi chép lại toàn bộ phần tử đang có sang list mới.
- Với 100.000 sự kiện, tổng số lượt chép khoảng 5 tỉ lần (0 + 1 + 2 + ... + 99.999 = 4.999.950.000).
- Độ phức tạp thời gian là O(n^2).

## 4. Thời gian đo được

| Số sự kiện | Thời gian (giây) |
|---|---|
| 5.000 | |
| 10.000 | |
| 20.000 | |


## 5. sys.getsizeof đo phần nào
- sys.getsizeof(log) chỉ đo phần khung của list chứa địa chỉ các phần tử, không đo dung lượng của các chuỗi bên trong.
- Vì vậy dù chuỗi dài 1.000 ký tự, phần khung list vẫn chỉ tốn 64 byte.

## 6. Bộ dữ liệu thử

| Hàm | Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| simulate_append | 5 | (8, 7) | (8, 7) |
| simulate_append | 1000 | (1024, 1023) | (1024, 1023) |
| log_bytes | ["x" * 1000] | 1105 | 1105 |
