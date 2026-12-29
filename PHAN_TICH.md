# Phân tích và thiết kế: kỳ nghỉ k đêm rẻ nhất

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
| ----------------- | ---------------------------- | --------------------- | ------------------------ |
| `window_totals` | `nightly`: `list[int]` giá từng đêm; `k`: `int` số đêm | `list[int]` gồm `len(nightly) - k + 1` tổng của mọi cửa sổ `k` đêm liên tiếp; phần tử thứ `d` là tổng kỳ nghỉ nhận ngày `d` | `k <= 0`: ném `ValueError("số đêm phải lớn hơn 0")`; `k > len(nightly)` (kể cả bảng rỗng): `[]`; `k = 1`: bản sao `nightly`; `k = n`: list một phần tử |
| `cheapest_stay` | `nightly`: `list[int]`; `k`: `int` | `tuple(int, int)` = `(ngày nhận phòng, tổng giá)` rẻ nhất; bằng giá chọn ngày sớm nhất | `k <= 0`: `ValueError("số đêm phải lớn hơn 0")`; `k > len(nightly)` hoặc bảng rỗng: `None` |
| `stays_within` | `nightly`: `list[int]`; `k`: `int`; `budget`: `int` (hoặc số) | `list[int]` ngày nhận phòng tăng dần có tổng `<= budget` (bằng được tính) | `k <= 0`: `ValueError`; `k > len(nightly)`: `[]`; không ngày nào vừa: `[]` |
| `stay_report` | `nightly`: `list[int]`; `k`: `int`; `budget`: số | `list[str]` hai dòng: `"<k> đêm rẻ nhất: nhận ngày <d>, tổng <tổng>"` và `"Vừa ngân sách <budget>: nhận ngày <danh sách>"`; không ngày nào vừa thì `"Vừa ngân sách <budget>: nhận ngày không có ngày nào"` | `k <= 0`: `ValueError`; `k > len(nightly)`: list một dòng `"<k> đêm: bảng giá chỉ có <n> đêm"` (bảng rỗng: `"<k> đêm: bảng giá chỉ có 0 đêm"`) |

## 2. Quy trình bốn bước

1. **Lời giải tính lại từ đầu:** với mỗi ngày nhận phòng `d` từ `0` đến `n - k`, cộng `nightly[d] + ... + nightly[d + k - 1]`. Đúng nhưng tốn `k` phép cộng cho mỗi ngày, tổng `(n - k + 1) · k` phép cộng.
2. **Phần việc lặp thừa:** kỳ nghỉ ở ngày `d + 1` gồm các đêm `d + 1 ... d + k`, tức chính kỳ nghỉ ngày `d` bỏ đêm `nightly[d]` và thêm đêm `nightly[d + k]`. Có `k - 1` đêm chung bị cộng lại vô ích.
3. **Bỏ phần lặp:** tính tổng cửa sổ đầu một lần, sau đó mỗi lần dời sang phải cập nhật `total = total + nightly[d + k] - nightly[d]` — chỉ thêm một đêm mới và bớt một đêm cũ. Đây là cửa sổ trượt kích thước cố định.
4. **Cách đối chiếu:** kiểm tra `window_totals` với công thức tính lại `sum(a[i:i+k])` trên nhiều mảng ngẫu nhiên nhỏ (kể cả rỗng, `k = 1`, `k > n`, dữ liệu bằng nhau); đối chiếu `stays_within` và `cheapest_stay` với kết quả vét cạn từ các tổng đó; kiểm thử biên các bẫy; cuối cùng đo thời gian với `n = 365.000`, `k = 90.000`.

## 3. Giải thuật window_totals và lưu đồ

**Các bước:**

- **B1.** Nếu `k <= 0`: ném `ValueError("số đêm phải lớn hơn 0")`.
- **B2.** `n = len(nightly)`. Nếu `k > n`: trả `[]`.
- **B3.** Tính tổng cửa sổ đầu: `total = sum(nightly[0:k])`; khởi tạo `totals = [total]`.
- **B4.** Với `i` từ `k` đến `n - 1`:
  - thêm `nightly[i]`, bớt `nightly[i - k]`: `total = total + nightly[i] - nightly[i - k]`;
  - nối `total` vào `totals` (đây là tổng kỳ nghỉ nhận ngày `i - k + 1`).
- **B5.** Trả `totals`.

**Lưu đồ:**

```text
            +------------------+
            |      Bắt đầu     |
            +---------+--------+
                      |
                      v
              +---------------+
              |   k <= 0 ?    |---- Có ----> Ném ValueError("số đêm phải lớn hơn 0")
              +-------+-------+
                      | Không
                      v
              +---------------+
              |   k > n ?     |---- Có ----> Trả []
              +-------+-------+
                      | Không
                      v
        +-----------------------------+
        | total = sum(nightly[0:k])   |
        | totals = [total]            |
        | i = k                       |
        +--------------+--------------+
                       |
                       v
                +--------------+
                |  i < n ?     |---- Không ----> Trả totals ----> Kết thúc
                +------+-------+
                       | Có
                       v
        +-----------------------------------------+
        | total = total + nightly[i] - nightly[i-k]|
        | totals.append(total)                    |
        | i = i + 1                               |
        +------------------+----------------------+
                           |
                           +---- quay lại kiểm tra i < n
```

## 4. Chạy tay k = 3

Bảng giá kịch bản:
`nightly = [800, 800, 950, 1200, 1200, 800, 750, 750, 800, 950, 1300, 1300, 850, 700]` (`n = 14`).

Khởi tạo cửa sổ đầu (ngày nhận 0, đêm 0, 1, 2): `total = 800 + 800 + 950 = 2550`.

| i | Thêm nightly[i] | Bớt nightly[i - 3] | Tổng mới | Ngày nhận phòng |
| - | ---------------- | ------------------- | ---------- | ------------------ |
| 3 | 1200 | 800 | 2550 + 1200 - 800 = 2950 | 1 |
| 4 | 1200 | 800 | 2950 + 1200 - 800 = 3350 | 2 |
| 5 | 800 | 950 | 3350 + 800 - 950 = 3200 | 3 |
| 6 | 750 | 1200 | 3200 + 750 - 1200 = 2750 | 4 |
| 7 | 750 | 1200 | 2750 + 750 - 1200 = 2300 | 5 |
| 8 | 800 | 800 | 2300 + 800 - 800 = 2300 | 6 |

Sau 6 lần trượt đầu, kết quả khớp với tính tay:
- ngày 5: `800 + 750 + 750 = 2300`
- ngày 6: `750 + 750 + 800 = 2300` (bằng giá với ngày 5, `cheapest_stay` giữ ngày 5 vì sớm hơn).

## 5. Bộ dữ liệu thử

Dùng `N = [800, 800, 950, 1200, 1200, 800, 750, 750, 800, 950, 1300, 1300, 850, 700]`.

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
| ---------- | -------------------- | --------------------- |
| `stay_report(N, 3, 2500)` (bẫy 1 — bằng giá chọn ngày sớm nhất; ngày 5 và 6 cùng 2300) | `["3 đêm rẻ nhất: nhận ngày 5, tổng 2300", "Vừa ngân sách 2500: nhận ngày 5, 6, 7"]` | giống mong đợi |
| `stay_report(N, 3, 2000)` (không ngày nào vừa ngân sách) | `["3 đêm rẻ nhất: nhận ngày 5, tổng 2300", "Vừa ngân sách 2000: nhận ngày không có ngày nào"]` | giống mong đợi |
| `stay_report(N, 14, 14000)` (bẫy 4 — `k = n`, một kỳ nghỉ, tổng tay 13150) | `["14 đêm rẻ nhất: nhận ngày 0, tổng 13150", "Vừa ngân sách 14000: nhận ngày 0"]` | giống mong đợi |
| `stay_report(N, 15, 9999)` (bẫy 2 — `k > n`) | `["15 đêm: bảng giá chỉ có 14 đêm"]` | giống mong đợi |
| `window_totals(N, 1)` (bẫy 4 — `k = 1`) | trả đúng bản sao `N` | `True` (bằng `N`) |
| `stay_report(N, 0, 1000)` (bẫy 3 — `k <= 0`) | ném `ValueError("số đêm phải lớn hơn 0")` | `ValueError: số đêm phải lớn hơn 0` |
| `cheapest_stay([500, 300, 300, 500, 300, 300], 2)` (bẫy 1 — nhiều tổng bằng nhau) | `(1, 600)` | `(1, 600)` |
| `window_totals([], 2)`, `cheapest_stay([], 2)`, `stays_within([], 2, 1000)` (bẫy 2 — bảng rỗng) | `[]`, `None`, `[]` | `[]`, `None`, `[]` |
| `cheapest_stay(a, 90000)` với `a` dài 365.000 (bẫy 5) | trả kết quả hợp lệ trong dưới 2 giây | `(0, 94455000)`, khoảng 0,18 giây |

Kiểm tra bổ sung:
- `window_totals(N, 3)` ra `[2550, 2950, 3350, 3200, 2750, 2300, 2300, 2500, 3050, 3550, 3450, 2850]` — khớp cộng tay.
- `cheapest_stay(N, 3) = (5, 2300)`, `stays_within(N, 3, 2500) = [5, 6, 7]`.
- `python ky_nghi_re_nhat.py` in đúng 8 dòng kịch bản.
- `pytest -q`: 6 passed.

## 6. Độ phức tạp, số phép cộng

Gọi `n = len(nightly)`, số cửa sổ `w = n - k + 1`, số lần trượt `n - k`.

- **Tính lại từ đầu:** mỗi cửa sổ cộng `k` số (`k - 1` phép cộng nếu cộng dồn từ số đầu, tính thận trọng `k` phép cộng), tổng `O(w · k) = O((n - k + 1) · k)`, xấu nhất `O(n · k)`. Với `n = 365.000`, `k = 90.000`: `w = 275.001`, số phép cộng khoảng `275.001 × 90.000 = 24.750.090.000` (khoảng 24,75 tỉ phép cộng) — quá chậm.
- **Cửa sổ trượt:** khởi tạo `k` phép cộng (thực tế `k - 1` nếu cộng từ phần tử đầu), mỗi lần trượt `1` phép cộng và `1` phép trừ (2 phép tính). Tổng thời gian `O(n)` (chính xác `O(k + (n - k)) = O(n)`). Với `n = 365.000`, `k = 90.000`: khởi tạo 90.000 phép cộng; `n - k = 275.000` lần trượt, mỗi lần 1 cộng + 1 trừ → khoảng `90.000 + 2 × 275.000 = 640.000` phép tính (trong đó 365.000 phép cộng và 275.000 phép trừ), ít hơn khoảng 38.000 lần so với tính lại.
- **Bộ nhớ:** `window_totals` trả list `w` phần tử nên bộ nhớ đầu ra `O(w) = O(n)`; ngoài kết quả chỉ cần `O(1)` biến phụ (`total`, `i`). `cheapest_stay` và `stays_within` dùng lại `window_totals` nên cũng `O(n)` thời gian và `O(n)` bộ nhớ cho list tổng trung gian.
