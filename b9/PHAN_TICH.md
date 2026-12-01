# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | `text`: chuỗi `str` dạng `"HH:MM"` | Số nguyên `int` từ `0` đến `23` (VD: `"20:15"` → `20`) | Bẫy 1 (`" 09:05 "`): `9`. Bẫy 2 (`"24:10"`, `"07:60"`, `"9:05"`, `"ab:cd"`, `""`): `None` |
| `count_by_hour(times)` | `times`: `list[str]` các chuỗi thời điểm | Tuple `(counts, invalid)` với `counts` là `list[int]` 24 phần tử, `invalid` là `int` | Bẫy 1: cộng vào ô giờ tương ứng. Bẫy 2: tăng `invalid` thêm 1. Bẫy 5 (rỗng/toàn lỗi): `([0]*24, len(times))` |
| `peak_hour_message(times)` | `times`: `list[str]` các chuỗi thời điểm | Chuỗi `str` thông báo giờ cao điểm (VD: `"Giờ cao điểm: 20:00 - 20:59 (3 đơn). Bỏ qua 3 dòng lỗi."`) | Bẫy 3 (bằng nhau): chọn giờ sớm hơn. Bẫy 4 (giờ `< 10`): thêm số `0` ở đầu (`00`, `08`). Bẫy 5 (không có đơn hợp lệ): `"Chưa có đơn hàng hợp lệ. Bỏ qua X dòng lỗi."` |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

- Một ngày chỉ có đúng **24 khung giờ tròn** (`0` đến `23`). Bài toán chỉ cần biết **số lượng đơn** ở mỗi khung giờ để tìm giờ có nhiều đơn nhất, không cần lưu chi tiết từng đơn hay phút đặt hàng. Vì vậy chỉ cần một mảng cố định 24 ô đếm `counts = [0] * 24`.
- Với danh sách chạy thử `["20:15", " 09:05 ", "20:47", "13:30", "24:10", "21:02", "07:60", "20:59", "9:05", "13:01", "21:40"]` (3 dòng lỗi là `"24:10"`, `"07:60"`, `"9:05"`), các ô khác 0 là:

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour

1. Kiểm tra kiểu dữ liệu (`isinstance(text, str)`); nếu không phải chuỗi thì trả về `None`.
2. Xóa khoảng trắng hai đầu: `cleaned = text.strip()`.
3. Kiểm tra độ dài `len(cleaned) == 5` và ký tự ở giữa `cleaned[2] == ":"`.
4. Kiểm tra 2 ký tự giờ (`cleaned[:2]`) và 2 ký tự phút (`cleaned[3:]`) đều là chữ số ASCII (`0`–`9`).
5. Chuyển sang số nguyên `hour = int(cleaned[:2])`, `minute = int(cleaned[3:])`.
6. Kiểm tra miền giá trị `0 <= hour <= 23` và `0 <= minute <= 59`; đúng thì trả về `hour`, sai thì trả về `None`.

- **Vì sao phải kiểm tra độ dài, dấu `:` và chữ số trước khi gọi `int()`?** Để đảm bảo đúng định dạng `"HH:MM"` (loại các chuỗi như `"9:05"`, `"12-30"`, `"+1:05"`, `""`) và tránh chương trình bị văng ngoại lệ `ValueError` hoặc `IndexError` khi gặp chuỗi rỗng hay chuỗi chứa chữ cái như `"ab:cd"`.

## 4. Mã giả của peak_hour_message

```text
HÀM peak_hour_message(times):
    counts, invalid_count ← count_by_hour(times)
    best_hour ← 0
    best_count ← counts[0]
    CHO hour TỪ 1 ĐẾN 23:
        NẾU counts[hour] > best_count:   # Dùng dấu > (không dùng >=) để giữ lại giờ sớm hơn khi bằng nhau
            best_count ← counts[hour]
            best_hour ← hour
    NẾU best_count == 0:
        TRẢ VỀ "Chưa có đơn hàng hợp lệ. Bỏ qua {invalid_count} dòng lỗi."
    TRẢ VỀ "Giờ cao điểm: {best_hour:02d}:00 - {best_hour:02d}:59 ({best_count} đơn). Bỏ qua {invalid_count} dòng lỗi."
```

- Chỗ bảo đảm chọn khung giờ sớm hơn khi bằng nhau: vòng lặp duyệt `hour` tăng dần từ `1` đến `23` và điều kiện cập nhật dùng phép so sánh **lớn hơn hẳn (`>`)**, nên nếu có khung giờ muộn hơn có cùng `counts[hour] == best_count`, `best_hour` sẽ không bị ghi đè.

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

So với cách lưu tất cả các giờ rồi sắp xếp:
- Cách lưu tất cả các giờ vào list rồi sắp xếp tốn **O(n log n)** thời gian và **O(n)** bộ nhớ phụ (tăng tuyến tính theo hàng trăm nghìn đơn).
- Cách dùng 24 ô đếm chỉ duyệt danh sách một lần nên thời gian là **O(n)** (nhanh hơn) và bộ nhớ phụ chỉ là **O(1)** (cố định 24 ô đếm, không phụ thuộc số đơn `n`).

## 6. Thêm khung giờ vắng nhất

- Để tìm thêm **khung giờ vắng nhất** (trong các giờ có ít nhất một đơn), chỉ cần duyệt lại chính mảng `counts` gồm 24 phần tử đó (tìm `hour` có `counts[hour] > 0` và `counts[hour]` nhỏ nhất, dùng `<` để ưu tiên giờ sớm hơn nếu bằng nhau).
- Không cần lưu thêm dữ liệu từng đơn, chỉ thêm vài biến đơn (`min_hour`, `min_count`).
- Độ phức tạp **không thay đổi**: thời gian vẫn là **O(n)** (thêm một vòng lặp 24 bước là O(1)) và bộ nhớ phụ vẫn là **O(1)**.
