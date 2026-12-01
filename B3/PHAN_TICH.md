# Phân tích lỗi: phát hiện đơn đặt trùng

## 1. Các cặp (i, j) cho kết quả "trùng" với 5 đơn mẫu

| i | j | Hai đơn | Lý do sai (so với chính nó / đếm hai lần / đúng) |
|---|---|---|---|
| 0 | 0 | DH3001 và DH3001 | So với chính nó |
| 0 | 2 | DH3001 và DH3003 | Đúng |
| 1 | 1 | DH3002 và DH3002 | So với chính nó |
| 2 | 0 | DH3003 và DH3001 | Đếm hai lần (trùng với cặp 0, 2) |
| 2 | 2 | DH3003 và DH3003 | So với chính nó |
| 3 | 3 | DH3004 và DH3004 | So với chính nó |
| 4 | 1 | DH3005 và DH3002 | Đúng (có mặt trong kết quả 7 cặp của đề khi vòng ngoài chạy tới i = 4; còn code gốc để `range(n-1)` nên dừng ở i = 3) |

Các cặp tự so một đơn với chính nó là `(0, 0)`, `(1, 1)`, `(2, 2)`, `(3, 3)`. Cặp bị đếm lặp hai lần là `(0, 2)` và `(2, 0)`.

## 2. Giá trị j bị bỏ sót và ví dụ

Với `range(n - 1)`, biến `j` chỉ chạy từ 0 đến `n - 2`, không bao giờ nhận giá trị `n - 1` (tức vị trí 4 ở danh sách 5 đơn).

Ví dụ: Thay đơn cuối cùng ở vị trí 4 bằng `{"code": "DH3009", "buyer": "chi.le", "product": "SP03"}` (mua trùng với đơn DH3004 ở vị trí 3). Khi chạy code cũ thì cả `i` và `j` đều chỉ dừng ở 3, không bao giờ đọc tới vị trí 4 nên cặp trùng thật giữa DH3004 và DH3009 bị bỏ sót.

## 3. Phạm vi đúng của vòng trong

Đổi vòng trong thành `for j in range(i + 1, n):` (vòng ngoài dùng `for i in range(n):`):
- Cho `j` bắt đầu từ `i + 1` nên `j` luôn lớn hơn `i`, nhờ vậy một đơn không tự so với chính nó và mỗi cặp hai đơn chỉ được so đúng 1 lần theo chiều `i < j`.
- Cho `j` chạy tới `n` (tức nhận giá trị cuối là `n - 1`) nên xét đủ đến đơn cuối cùng trong danh sách.

## 4. Số lượt vòng trong khi n = 5

| i | Các giá trị j | Số lượt |
|---|---|---|
| 0 | 1, 2, 3, 4 | 4 |
| 1 | 2, 3, 4 | 3 |
| 2 | 3, 4 | 2 |
| 3 | 4 | 1 |
| 4 | không có | 0 |

Tổng: 4 + 3 + 2 + 1 + 0 = 10 ; công thức n(n - 1)/2 cho: 5 * 4 / 2 = 10 (khớp nhau).

## 5. Vì sao là O(n²)

Hàm dùng hai vòng lặp lồng nhau cùng chạy theo n, tổng số lần so sánh là `n(n - 1)/2 = 0.5n^2 - 0.5n`. Số hạng tăng nhanh nhất là `n^2` nên độ phức tạp thời gian là `O(n^2)` chứ không phải `O(n)`.

Sau khi sửa, số lần so sánh giảm đi một nửa nhưng trong quy tắc Big-O ta bỏ hệ số nhân `1/2` và bỏ số hạng bậc thấp `- 0.5n`, vì vậy Big-O rút gọn vẫn giữ nguyên là `O(n^2)`.

## 6. Tỉ lệ tăng khi n tăng 10 lần

Với 100 đơn hàm thực hiện 4.950 lần so sánh, còn với 1.000 đơn là 499.500 lần so sánh. Lấy `499500 / 4950` xấp xỉ 100,9 lần, tức khi số đơn tăng 10 lần thì số lần so sánh tăng khoảng 100 lần.

Kết quả này khớp đúng với phản ánh của nhóm hạ tầng khi thấy số đơn tăng gấp 10 thì thời gian chạy tăng cỡ 100 lần.

## 7. Số lần so sánh với 100.000 đơn

Thay `n = 100000` vào công thức `n(n - 1)/2`, ta có `100000 * 99999 / 2 = 4.999.950.000` lần so sánh (xấp xỉ 5 tỉ lần so sánh).
