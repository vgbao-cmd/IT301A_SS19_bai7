# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Cây chia theo `mid = len(a) // 2`. Mỗi nút ghi `mã:giá` theo thứ tự trước khi trộn; giá tính bằng nghìn đồng.

```text
[FT101:250, FT108:290, FT102:310, FT103:250, FT110:275, FT105:290]
├─ Trái: [FT101:250, FT108:290, FT102:310]
│  ├─ Trái: [FT101:250]
│  └─ Phải: [FT108:290, FT102:310]
│     ├─ Trái: [FT108:290]
│     └─ Phải: [FT102:310]
└─ Phải: [FT103:250, FT110:275, FT105:290]
   ├─ Trái: [FT103:250]
   └─ Phải: [FT110:275, FT105:290]
      ├─ Trái: [FT110:275]
      └─ Phải: [FT105:290]
```

| Lần trộn | Hai nửa đã xếp (trái và phải) | So sánh theo mã cũ | Kết quả |
|---|---|---|---|
| 1 | `[FT108]` và `[FT102]` | `290 < 310`: lấy `FT108`, nối phần còn lại bên phải. | `[FT108, FT102]` |
| 2 | `[FT101]` và `[FT108, FT102]` | `250 < 290`: lấy `FT101`, nối hai chuyến bên phải. | `[FT101, FT108, FT102]` |
| 3 | `[FT110]` và `[FT105]` | `275 < 290`: lấy `FT110`, nối phần còn lại bên phải. | `[FT110, FT105]` |
| 4 | `[FT103]` và `[FT110, FT105]` | `250 < 275`: lấy `FT103`, nối hai chuyến bên phải. | `[FT103, FT110, FT105]` |
| 5 (gốc) | `[FT101, FT108, FT102]` và `[FT103, FT110, FT105]` | `250 < 250`: sai, lấy phải (`FT103`); `250 < 275`: đúng, lấy trái (`FT101`); `290 < 275`: sai, lấy phải (`FT110`); `290 < 290`: sai, lấy phải (`FT105`). Nối `FT108, FT102` còn lại bên trái. | `[FT103, FT101, FT110, FT105, FT108, FT102]` |

## 2. Lần trộn đưa FT103 lên trước

Ở lần so đầu tiên của lần trộn gốc, đầu nửa trái là `FT101` (05:30, giá `250`), đầu nửa phải là `FT103` (09:15, giá `250`). Điều kiện `key(left[i]) < key(right[j])` thành `250 < 250`, cho kết quả sai. Nhánh `else` lấy `FT103` trước `FT101` dù `FT103` khởi hành muộn hơn.

## 3. Tính ổn định và dấu so sánh

Sắp xếp **ổn định** nghĩa là hai phần tử có khóa bằng nhau giữ nguyên thứ tự tương đối so với đầu vào. Mọi phần tử của nửa trái xuất hiện trước mọi phần tử của nửa phải trong đoạn đang chia. Do đó khi **hai đầu của hai nửa có cùng khóa**, vòng trộn phải lấy bên trái trước. Dấu `<` chuyển trường hợp hòa sang nhánh lấy bên phải; đổi thành `<=` giữ đúng thứ tự qua từng lần trộn và do đó qua cả cây đệ quy. Trên dữ liệu mẫu, cặp cùng giá `290` cũng trở về đúng thứ tự `FT108` trước `FT105`.

## 4. Vì sao lỗi không lộ khi giá khác nhau

Nếu mọi giá khác nhau, không có lần so nào gặp hai khóa bằng nhau. Khi đó `<` và `<=` luôn cho cùng kết quả, nên cả hai cách đều chọn đúng thứ tự giá. Điều này chỉ che lỗi mất ổn định; lỗi `k` âm vẫn có thể xảy ra dù mọi giá khác nhau.

## 5. Lát cắt với k âm và cách sửa

- Theo thứ tự của mã cũ, `ranked[:-1]` bỏ chuyến cuối là `FT102`, nên sau khi lấy mã sẽ trả `['FT103', 'FT101', 'FT110', 'FT105', 'FT108']`.
- Với `k = 0`, `ranked[:0]` là `[]`, nhưng mã cũ vẫn tốn công xếp cả danh sách trước khi cắt.
- Đặt `if k <= 0: return []` ngay đầu `cheapest()`, trước khi gọi `merge_sort_by()`. Với `k` dương lớn hơn số chuyến, `ranked[:k]` tự lấy hết danh sách đã xếp.

## 6. Dùng sorted thay thế

Về lý thuyết, `sorted(trips, key=lambda t: t[1])` cũng giữ quy định: `sorted()` ổn định, còn các chuyến đầu vào đã theo thứ tự giờ. Khi giá bằng nhau, thứ tự giờ ban đầu được giữ. Nếu đầu vào không theo giờ, chỉ xếp ổn định theo giá sẽ không tự đưa chuyến sớm lên trước. Bài làm dùng Merge sort tự viết theo yêu cầu, không thay bằng `sorted()` hoặc `sort()`.

## 7. Độ phức tạp và ý tưởng khi k nhỏ

Với `k > 0`, Merge sort chia thành `O(log n)` tầng, mỗi tầng chép và trộn tổng cộng `O(n)` phần tử. Với `n >= 2`, thời gian là `Θ(n log n)` khi việc tính khóa giá có chi phí cố định. Phần cắt và lấy mã tốn thêm `O(min(k, n))`. Bộ nhớ cực đại đồng thời là `O(n)` cho các nửa và danh sách trộn, bao gồm kết quả trả về có tối đa `n` mã; ngăn xếp đệ quy là `O(log n)`. Với `k <= 0`, hàm trả ngay trong `O(1)` thời gian và bộ nhớ.

Khi `k` rất nhỏ và `n` lớn, có thể duyệt một lượt và giữ tối đa `k` ứng viên trong **heap cực đại** theo khóa `(giá, chỉ số ban đầu)`. Khóa lớn nhất trong heap là ứng viên kém ưu tiên nhất, được thay khi gặp chuyến tốt hơn. Chỉ cần xếp `k` ứng viên cuối để hiển thị; thứ tự chỉ số giúp giữ chuyến sớm trước khi bằng giá. Với `2 <= k <= n`, thời gian là `O(n log k)` và bộ nhớ `O(k)`; với `k = 1` chỉ cần giữ giá trị nhỏ nhất khi duyệt.

## 8. Bộ dữ liệu thử

“Danh sách mẫu” là sáu chuyến trong cây chia ở mục 1 theo thứ tự giờ. Đã chạy từng ca và đối chiếu cả kết quả lẫn việc `trips` không thay đổi.

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Danh sách mẫu, `k = 0` | `[]` | `[]` — đạt |
| Danh sách mẫu, `k = 10` (lớn hơn 6) | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` — đạt |
| `trips = []`, `k = 3` | `[]` | `[]` — đạt |
| `[('05:30', 250, 'FT201'), ('09:15', 250, 'FT202'), ('13:00', 250, 'FT203')]`, `k = 3` | `['FT201', 'FT202', 'FT203']` | `['FT201', 'FT202', 'FT203']` — đạt |

Ca bổ sung: danh sách mẫu với `k = -1` trả `[]`. Demo in đúng bốn dòng mẫu và `pytest -q` đạt 5/5 test.
