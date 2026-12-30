# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

Với `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`:

```text
prefix = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]
chỉ số:   0   1   2    3    4    5    6    7    8    9   10
```

Với câu hỏi `"ngày 3 đến 5"`:
- Mã hiện tại tính `prefix[5] - prefix[3] = 266 - 131 = 135`.
- Thực tế phép trừ này chỉ cộng `revenue[3:5]` tức là **ngày 4 (`60`) và ngày 5 (`75`)**, bỏ sót ngày 3 (`51`).

## 2. Đổi ngày sang vị trí

Vì ngày trên lịch đánh số từ `1` còn `revenue` đánh số từ `0`, ngày `d` nằm ở `revenue[d - 1]`.

| Trên lịch | Đoạn `revenue[lo:hi]` | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | `revenue[2:5]` | `prefix[5] - prefix[2]` (`266 - 80 = 186`) |
| ngày `first_day` đến `last_day` | `revenue[first_day - 1 : last_day]` | `prefix[last_day] - prefix[first_day - 1]` |

## 3. Khoảng một ngày

- Trong mã cũ, khi `first_day == last_day == d`, hàm tính `prefix[d] - prefix[d]` nên **mọi khoảng một ngày đều trả về `0`**.
- Sau khi sửa, `period_total(prefix, 1, 1)` tính:
  `prefix[1] - prefix[0] = 42 - 0 = 42` triệu đồng (đúng doanh thu ngày 1).

## 4. Không truy cập ngoài mảng

- `prefix` có độ dài `n + 1`, các chỉ số hợp lệ là `0` đến `n`.
- Khi `1 <= first_day <= last_day <= n`:
  - `0 <= first_day - 1 <= n - 1` (luôn hợp lệ).
  - `1 <= last_day <= n` (luôn hợp lệ).
- Khi `first_day = 1`, hàm dùng phần tử lính canh **`prefix[0] = 0`**, không bao giờ bị âm hay vượt biên.

## 5. Vì sao chậm

- Dòng gây chậm nằm trong `answer_all`:
  ```python
  prefix = build_prefix(revenue)
  ```
  đang đặt **bên trong vòng lặp `for first_day, last_day in queries:`**, khiến mảng cộng dồn bị dựng lại từ đầu cho từng câu hỏi.
- Với `n = 20.000` ngày và `q = 20.000` câu hỏi:
  - Trước khi sửa: khoảng `20.000 × 20.000 = 400.000.000` phép cộng.
  - Sau khi sửa (đưa `build_prefix` ra trước vòng lặp): chỉ còn `20.000` phép cộng để dựng `prefix` (và `20.000` phép trừ để trả lời).

## 6. Khi dữ liệu thay đổi

Nếu doanh thu của một ngày thay đổi sau khi đã dựng `prefix`, các phần tử `prefix` từ ngày đó trở về sau sẽ **bị cũ (lệch kết quả)** nên mọi câu hỏi chứa ngày đó sẽ trả sai. Khi đó cần dựng lại `prefix` (hoặc dùng cấu trúc dữ liệu hỗ trợ cập nhật điểm như Fenwick Tree / Segment Tree nếu cập nhật xảy ra thường xuyên).

## 7. Độ phức tạp trước và sau khi sửa

Gọi `n = len(revenue)` và `q = len(queries)`:
- **Trước khi sửa:** **$O(q \cdot n)$** thời gian, $O(n + q)$ bộ nhớ.
- **Sau khi sửa:** **$O(n + q)$** thời gian (dựng `prefix` mất $O(n)$, trả lời `q` câu hỏi mỗi câu $O(1)$), $O(n + q)$ bộ nhớ.

## 8. Bộ dữ liệu thử

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Chỉ ngày đầu: `(1, 1)` | `42` triệu đồng | `42` triệu đồng |
| Chỉ ngày cuối: `(10, 10)` | `63` triệu đồng | `63` triệu đồng |
| Cả đợt: `(1, 10)` | `42+38+51+60+75+80+47+39+55+63 = 550` triệu đồng | `550` triệu đồng |
| Hai ngày liền nhau: `(3, 4)` | `51 + 60 = 111` triệu đồng | `111` triệu đồng |
| Không có câu hỏi: `queries = []` | `[]` | `[]` |
