# Phân tích và thiết kế: kỳ nghỉ k đêm rẻ nhất

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `window_totals` | `nightly`: list số nguyên (giá từng đêm, nghìn đồng); `k`: int | list tổng giá của `len(nightly) - k + 1` kỳ nghỉ k đêm liên tiếp; phần tử thứ d là tổng `nightly[d] + ... + nightly[d + k - 1]`. `k = 1` trả lại đúng các giá trị của `nightly`; `k = n` trả list một phần tử là tổng cả bảng | `k <= 0`: báo `ValueError("số đêm phải lớn hơn 0")`; `k > n` hoặc `nightly` rỗng: trả `[]` |
| `cheapest_stay` | `nightly`, `k` như trên | tuple `(ngày nhận phòng: int, tổng giá: int)` của kỳ rẻ nhất; bằng giá thì lấy ngày nhận phòng sớm nhất; `k = 1`: `(vị trí giá nhỏ nhất, giá đó)`; `k = n`: `(0, tổng cả bảng)` | `k > n` hoặc bảng rỗng: `None`; `k <= 0`: báo `ValueError` (do gọi `window_totals`) |
| `stays_within` | `nightly`, `k`, `budget`: int (ngân sách, nghìn đồng) | list các ngày nhận phòng tăng dần có tổng giá `<= budget` (bằng ngân sách vẫn tính); không có ngày nào thì `[]` | `k > n` hoặc bảng rỗng: `[]`; `k <= 0`: báo `ValueError` |
| `stay_report` | `nightly`, `k`, `budget` | list hai dòng: `"{k} đêm rẻ nhất: nhận ngày {day}, tổng {total}"` và `"Vừa ngân sách {budget}: nhận ngày {các ngày cách nhau bởi dấu phẩy}"`; không ngày nào vừa ngân sách thì dòng hai là `"Vừa ngân sách {budget}: nhận ngày không có ngày nào"`; bằng giá chọn ngày sớm nhất | `k > n` hoặc bảng rỗng: list một dòng `"{k} đêm: bảng giá chỉ có {n} đêm"`; `k <= 0`: báo `ValueError` |

## 2. Quy trình bốn bước

**Bước 1 – Lời giải tính lại từ đầu:** Với mỗi ngày nhận phòng `d` từ `0` đến `n - k`, cộng lại `nightly[d] + ... + nightly[d + k - 1]`. Cách này đúng nhưng mỗi kỳ tốn `k` phép cộng, tổng cộng `k × (n - k + 1)` phép cộng, tức O(nk), quá chậm với `n = 365.000`, `k = 90.000`.

**Bước 2 – Phần việc lặp thừa:** Hai kỳ nghỉ liền nhau (nhận ngày `d` và `d + 1`) dùng chung `k - 1` đêm: `nightly[d + 1] ... nightly[d + k - 1]`. Nếu tính lại cả k đêm thì đã cộng lặp lại `k - 1` đêm vừa có. Thực ra chỉ cần bỏ đêm cũ `nightly[d]` và thêm đêm mới `nightly[d + k]`.

**Bước 3 – Kỹ thuật bỏ phần lặp:** Dùng cửa sổ trượt kích thước cố định `k`. Tính tổng cửa sổ đầu tiên `nightly[0:k]` một lần; mỗi lần trượt sang phải một ngày: `total = total + nightly[i] - nightly[i - k]` (thêm đêm mới, bớt đêm cũ). Mỗi bước chỉ còn O(1), cả bài toán còn O(n). Kèm theo: kiểm tra `k <= 0` báo lỗi, `k > n` trả rỗng, khi chọn kỳ rẻ nhất dùng phép so sánh `<` để giữ ngày sớm nhất khi bằng giá, khi lọc ngân sách dùng `<=` để tính cả trường hợp bằng ngân sách; `cheapest_stay` và `stays_within` gọi lại `window_totals`.

**Bước 4 – Cách đối chiếu:**
- Chạy tay bảng `k = 3` ở mục 4 rồi so với kết quả chương trình.
- So với cách tính lại trên 300 bộ dữ liệu ngẫu nhiên (test `test_doi_chieu_cach_tinh_lai`): `window_totals` so với `[sum(a[i:i + k]) ...]`, `stays_within` so với lọc danh sách tổng tính lại, `cheapest_stay` so với `min` rồi `index` (lấy vị trí nhỏ nhất khi bằng giá).
- Kiểm tra đủ 5 bẫy bằng bộ dữ liệu thử ở mục 5, chạy `pytest -q` xanh cả 6 test và đo bộ dữ liệu lớn 365.000 đêm, `k = 90.000` phải xong dưới 2 giây.

## 3. Giải thuật window_totals và lưu đồ

**Các bước:**

- **B1.** Nếu `k <= 0`: báo `ValueError("số đêm phải lớn hơn 0")` và dừng.
- **B2.** `n = len(nightly)`. Nếu `k > n`: trả về `[]` và dừng.
- **B3.** Tính tổng cửa sổ đầu tiên: `total = sum(nightly[:k])`; `totals = [total]`.
- **B4.** Với `i` từ `k` đến `n - 1`:
  - cộng đêm mới và trừ đêm cũ: `total = total + nightly[i] - nightly[i - k]`;
  - thêm `total` vào cuối `totals`.
- **B5.** Trả về `totals`.

**Lưu đồ:**

```text
Bắt đầu
   |
   v
Nhập nightly, k
   |
   v
k <= 0 ? --Có--> Báo ValueError("số đêm phải lớn hơn 0") --> Kết thúc
   |
  Không
   v
k > len(nightly) ? --Có--> Trả [] --> Kết thúc
   |
  Không
   v
total = sum(nightly[:k])
totals = [total]
i = k
   |
   v
i < len(nightly) ? --Không--> Trả totals --> Kết thúc
   |
  Có
   v
total = total + nightly[i] - nightly[i - k]
totals.append(total)
i = i + 1
   |
   +-------------------> quay lại kiểm tra i < len(nightly)
```

## 4. Chạy tay k = 3

Kịch bản: `nightly = [800, 800, 950, 1200, 1200, 800, 750, 750, 800, 950, 1300, 1300, 850, 700]`.

Khởi tạo cửa sổ đầu (ngày nhận phòng 0): `800 + 800 + 950 = 2550`.

| i | Thêm nightly[i] | Bớt nightly[i - 3] | Tổng mới | Ngày nhận phòng |
|---|---|---|---|---|
| 3 | 1200 | 800 | `2550 + 1200 - 800 = 2950` | 1 |
| 4 | 1200 | 800 | `2950 + 1200 - 800 = 3350` | 2 |
| 5 | 800 | 950 | `3350 + 800 - 950 = 3200` | 3 |
| 6 | 750 | 1200 | `3200 + 750 - 1200 = 2750` | 4 |
| 7 | 750 | 1200 | `2750 + 750 - 1200 = 2300` | 5 |
| 8 | 800 | 800 | `2300 + 800 - 800 = 2300` | 6 |

Kết quả khớp với `window_totals(nightly, 3) = [2550, 2950, 3350, 3200, 2750, 2300, 2300, 2500, 3050, 3550, 3450, 2850]`. Ngày 5 và ngày 6 cùng tổng 2300 nên `cheapest_stay` chọn ngày sớm hơn là ngày 5.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|
| Kịch bản `nightly` 14 đêm, `k = 3`, `budget = 2500`: `stay_report(nightly, 3, 2500)` | `["3 đêm rẻ nhất: nhận ngày 5, tổng 2300", "Vừa ngân sách 2500: nhận ngày 5, 6, 7"]` | `["3 đêm rẻ nhất: nhận ngày 5, tổng 2300", "Vừa ngân sách 2500: nhận ngày 5, 6, 7"]` |
| Bẫy 1 – bằng giá: `nightly = [500, 300, 300, 500, 300, 300]`, `k = 2`, `budget = 600` | `window_totals` = `[800, 600, 800, 800, 600]`; `cheapest_stay` = `(1, 600)` (ngày 1 và 4 cùng 600, chọn ngày 1); `stays_within` = `[1, 4]` (bằng ngân sách vẫn tính) | `window_totals` = `[800, 600, 800, 800, 600]`; `cheapest_stay` = `(1, 600)`; `stays_within` = `[1, 4]` |
| Bẫy 2 – `k` lớn hơn số đêm: `nightly` 14 đêm, `k = 15`, `budget = 9999` | `window_totals` = `[]`; `cheapest_stay` = `None`; `stays_within` = `[]`; `stay_report` = `["15 đêm: bảng giá chỉ có 14 đêm"]` | `window_totals` = `[]`; `cheapest_stay` = `None`; `stays_within` = `[]`; `stay_report` = `["15 đêm: bảng giá chỉ có 14 đêm"]` |
| Bẫy 2 – bảng giá rỗng: `nightly = []`, `k = 2`, `budget = 1000` | `window_totals` = `[]`; `cheapest_stay` = `None`; `stays_within` = `[]`; `stay_report` = `["2 đêm: bảng giá chỉ có 0 đêm"]` | `window_totals` = `[]`; `cheapest_stay` = `None`; `stays_within` = `[]`; `stay_report` = `["2 đêm: bảng giá chỉ có 0 đêm"]` |
| Bẫy 3 – `k` không hợp lệ: `nightly` 14 đêm, `k = 0` và `k = -1` | `window_totals`, `cheapest_stay`, `stays_within`, `stay_report` đều báo `ValueError("số đêm phải lớn hơn 0")` | Cả bốn hàm đều báo `ValueError("số đêm phải lớn hơn 0")` với cả `k = 0` và `k = -1` |
| Bẫy 4 – `k = 1`: `nightly` 14 đêm, `k = 1`, `budget = 750` | `window_totals` = đúng `nightly`; `cheapest_stay` = `(13, 700)` (giá nhỏ nhất 700 ở đêm 13); `stays_within` = `[6, 7, 13]` (đêm 6, 7 giá 750 và đêm 13 giá 700) | `window_totals` = đúng `nightly`; `cheapest_stay` = `(13, 700)`; `stays_within` = `[6, 7, 13]` |
| Bẫy 4 – `k = n`: `nightly` 14 đêm, `k = 14`, `budget = 14000` | `window_totals` = `[13150]`; `cheapest_stay` = `(0, 13150)`; `stays_within` = `[0]`; `stay_report` = `["14 đêm rẻ nhất: nhận ngày 0, tổng 13150", "Vừa ngân sách 14000: nhận ngày 0"]` | `window_totals` = `[13150]`; `cheapest_stay` = `(0, 13150)`; `stays_within` = `[0]`; `stay_report` = `["14 đêm rẻ nhất: nhận ngày 0, tổng 13150", "Vừa ngân sách 14000: nhận ngày 0"]` |
| Bẫy 5 – dữ liệu lớn: `a = [600 + (i * 37) % 900 for i in range(365000)]`, `k = 90000` | `cheapest_stay` trả `(ngày rẻ nhất, tổng tương ứng)` và chạy dưới 2 giây; `window_totals` có 275.001 phần tử | `cheapest_stay` = `(0, 94455000)`, chạy khoảng 0,02 giây; `window_totals` có 275.001 phần tử |

## 6. Độ phức tạp, số phép cộng

- **Cách tính lại:** có `n - k + 1` kỳ nghỉ, mỗi kỳ cộng `k` đêm nên thời gian O(k(n - k + 1)) = O(nk); bộ nhớ phụ O(1) ngoài list kết quả. Với `n = 365.000`, `k = 90.000`: số kỳ là `365.000 - 90.000 + 1 = 275.001`; số phép cộng khoảng `90.000 × 275.001 = 24.750.090.000` (khoảng 24,75 tỷ phép cộng).
- **Cửa sổ trượt:** tính tổng đầu tốn `k` phép cộng; mỗi lần trượt tốn 1 phép cộng và 1 phép trừ, có `n - k` lần trượt, nên thời gian O(n). Với `n = 365.000`, `k = 90.000`: `90.000` phép cộng khởi tạo + `275.000` phép cộng thêm đêm mới + `275.000` phép trừ bớt đêm cũ = `365.000` phép cộng và `275.000` phép trừ (tổng 640.000 phép tính).
- **Bộ nhớ:** cửa sổ trượt chỉ dùng vài biến tổng nên bộ nhớ phụ O(1); riêng `window_totals` trả về list `n - k + 1` phần tử nên bộ nhớ của kết quả là O(n - k + 1).
