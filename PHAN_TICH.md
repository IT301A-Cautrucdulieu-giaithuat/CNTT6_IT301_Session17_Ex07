# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Biểu diễn mỗi chuyến dạng `Mã(giá)`:

```text
[FT101(250), FT108(290), FT102(310), FT103(250), FT110(275), FT105(290)]   (mid = 3)
├── [FT101(250), FT108(290), FT102(310)]                                    (mid = 1)
│   ├── [FT101(250)]                                                        (lá)
│   └── [FT108(290), FT102(310)]                                            (mid = 1)
│       ├── [FT108(290)]                                                    (lá)
│       └── [FT102(310)]                                                    (lá)
└── [FT103(250), FT110(275), FT105(290)]                                    (mid = 1)
    ├── [FT103(250)]                                                        (lá)
    └── [FT110(275), FT105(290)]                                            (mid = 1)
        ├── [FT110(275)]                                                    (lá)
        └── [FT105(290)]                                                    (lá)
```

Các lần trộn theo thứ tự thực thi của mã hiện tại (dùng dấu `<`):

1. **Trộn 1:** `[FT108(290)] + [FT102(310)]`
   - So `290 < 310` → `True` (lấy `FT108`), nối phần còn lại bên phải `FT102`.
   - Kết quả: `[FT108(290), FT102(310)]`.
2. **Trộn 2:** `[FT101(250)] + [FT108(290), FT102(310)]`
   - So `250 < 290` → `True` (lấy `FT101`), nối phần còn lại bên phải `FT108, FT102`.
   - Kết quả: `[FT101(250), FT108(290), FT102(310)]`.
3. **Trộn 3:** `[FT110(275)] + [FT105(290)]`
   - So `275 < 290` → `True` (lấy `FT110`), nối phần còn lại bên phải `FT105`.
   - Kết quả: `[FT110(275), FT105(290)]`.
4. **Trộn 4:** `[FT103(250)] + [FT110(275), FT105(290)]`
   - So `250 < 275` → `True` (lấy `FT103`), nối phần còn lại bên phải `FT110, FT105`.
   - Kết quả: `[FT103(250), FT110(275), FT105(290)]`.
5. **Trộn 5 (ở gốc):** `[FT101(250), FT108(290), FT102(310)] + [FT103(250), FT110(275), FT105(290)]`
   - So `FT101(250) < FT103(250)` → `False` → lấy `FT103` (`j = 1`).
   - So `FT101(250) < FT110(275)` → `True` → lấy `FT101` (`i = 1`).
   - So `FT108(290) < FT110(275)` → `False` → lấy `FT110` (`j = 2`).
   - So `FT108(290) < FT105(290)` → `False` → lấy `FT105` (`j = 3`).
   - Nối phần còn lại bên trái: `FT108(290), FT102(310)`.
   - Kết quả cuối: `[FT103(250), FT101(250), FT110(275), FT105(290), FT108(290), FT102(310)]`.

## 2. Lần trộn đưa FT103 lên trước

- `FT103` bị đưa lên trước `FT101` ở **lần trộn 5** (lần trộn cuối cùng ở gốc cây).
- Phép so sánh quyết định là `if key(left[i]) < key(right[j]):` (dòng 12), cụ thể `250 < 250` → `False`. Chương trình rơi vào nhánh `else` (dòng 15–17) nên chọn `right[0]` (`FT103`, giờ `09:15`) trước `left[0]` (`FT101`, giờ `05:30`).
- Cùng lỗi này, phép so `FT108(290) < FT105(290)` → `False` cũng đẩy `FT105` (`13:00`) lên trước `FT108` (`06:30`).

## 3. Tính ổn định và dấu so sánh

- **Tính ổn định:** một thuật toán sắp xếp gọi là ổn định nếu các phần tử có khóa bằng nhau vẫn giữ nguyên thứ tự tương đối ban đầu sau khi sắp xếp.
- **Vị trí cần trong vòng trộn:** ngay tại dòng điều kiện so sánh trong vòng lặp `while` (dòng 12). Trong Merge sort, mọi phần tử ở mảng `left` đều đứng trước mọi phần tử ở mảng `right` trong list gốc.
- **Vì sao dấu `<` làm mất tính ổn định:** khi `key(left[i]) == key(right[j])`, biểu thức `<` trả về `False` nên thuật toán rẽ sang nhánh `else` và lấy phần tử bên `right` trước — đảo ngược thứ tự gốc của các chuyến cùng giá. Đổi `<` thành `<=` buộc vòng trộn luôn ưu tiên lấy phần tử bên `left` khi bằng khóa, giữ nguyên tính ổn định.

## 4. Vì sao lỗi không lộ khi giá khác nhau

Khi mọi chuyến đều có giá vé đôi một khác nhau, trường hợp `key(left[i]) == key(right[j])` không bao giờ xảy ra. Với hai giá trị khác nhau, `<` và `<=` luôn cho cùng kết quả `True`/`False`, nên mã cũ và mã đã sửa hoạt động giống hệt nhau.

## 5. Lát cắt với k âm và cách sửa

- **Với `k = -1`:** trong Python, chỉ số âm tính từ cuối list (`-1` là phần tử cuối cùng), nên `ranked[:-1]` lấy tất cả phần tử từ đầu đến sát phần tử cuối (bỏ `FT102` giá `310`). Trên mã hiện tại, kết quả là `['FT103', 'FT101', 'FT110', 'FT105', 'FT108']` (5 chuyến).
- **Với `k = 0`:** `ranked[:0]` trả về `[]` (trường hợp `k = 0` không bị lỗi, chỉ sai khi `k` âm).
- **Cách sửa:** thêm điều kiện chặn ngay đầu hàm `cheapest(trips, k)` trước khi gọi `merge_sort_by`:

```python
if k <= 0:
    return []
```

## 6. Dùng sorted thay thế

**Có.** Hàm `sorted(trips, key=lambda t: t[1])` của Python (Timsort) đảm bảo tính ổn định. Vì `trips` ban đầu đã xếp tăng dần theo giờ khởi hành, các chuyến cùng giá (`250`: `FT101`, `FT103`; `290`: `FT108`, `FT105`) vẫn giữ đúng thứ tự chuyến sớm trước: `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']`.

## 7. Độ phức tạp và ý tưởng khi k nhỏ

- **Độ phức tạp thời gian của `cheapest`:** gọi `n = len(trips)`. Với `k <= 0`, hàm trả về ngay trong `O(1)`. Với `k > 0`, `merge_sort_by` tốn `O(n log n)` trong mọi trường hợp (tốt nhất, trung bình, xấu nhất), và bước lấy `ranked[:k]` tốn `O(min(k, n))`. Tổng cộng: `O(n log n)`.
- **Bộ nhớ phụ:** `O(n)` cho các mảng con khi cắt (`a[:mid]`, `a[mid:]`), list `result` và `ranked` (kèm `O(log n)` ngăn xếp đệ quy vẫn nằm trong `O(n)`).
- **Ý tưởng khi `k` rất nhỏ (`k = 3`) và `n` lớn:** không cần sắp xếp toàn bộ `n` chuyến. Có thể dùng một max-heap kích thước `k` (duyệt một lượt, giữ lại `k` chuyến rẻ nhất và ưu tiên chuyến sớm hơn khi bằng giá) để giảm thời gian xuống `O(n log k)`; hoặc chạy `k` lượt tìm nhỏ nhất (dừng sớm như Selection sort) tốn `O(n * k)` thời gian và `O(k)` bộ nhớ phụ.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `k = 0`: `trips` (6 chuyến của đề), `k = 0` | `[]` | `[]` |
| `k` lớn hơn số chuyến: `trips` (6 chuyến của đề), `k = 10` | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` |
| List rỗng: `trips = []`, `k = 3` | `[]` | `[]` |
| Ba chuyến cùng giá: `[("06:00", 250, "FT201"), ("08:00", 250, "FT202"), ("10:00", 250, "FT203")]`, `k = 3` | `['FT201', 'FT202', 'FT203']` | `['FT201', 'FT202', 'FT203']` |