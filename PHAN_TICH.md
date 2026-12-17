# Phân tích lỗi: danh bạ tài xế

## 1. Chạy tay kịch bản (mã hiện tại)

Với `h = h + ord(ch)` và `return h % 8`:

| Ký tự | h của TX1001 | h của TX1010 |
|---|---|---|
| `'T'` (`84`) | `84` | `84` |
| `'X'` (`88`) | `172` | `172` |
| `'1'` (`49`) | `221` | `221` |
| `'0'` (`48`) | `269` | `269` |
| `'0'` (`48`) / `'1'` (`49`) | `317` | `318` |
| `'1'` (`49`) / `'0'` (`48`) | `366` | `366` |

- Chỉ số ô cuối cùng: `366 % 8 = 6` cho cả hai mã.
- **Vì sao hai mã cho cùng `h`:** Phép cộng có tính giao hoán, nên khi chỉ cộng dồn `ord(ch)` mà không nhân trọng số theo vị trí, mọi mã là hoán vị của cùng một tập ký tự luôn cho tổng `h` y hệt nhau.

## 2. Khoảng giá trị của h và số ô tối đa được dùng

- Với mã dạng `TX` + 5 chữ số (`TX00000` đến `TX99999`):
  - `ord('T') + ord('X') = 84 + 88 = 172`.
  - 5 chữ số `'0'` (`5 * 48 = 240`) đến 5 chữ số `'9'` (`5 * 57 = 285`).
  - Do đó `h` của mã hiện tại chỉ nằm trong khoảng **`[412, 457]`** (chỉ có đúng `46` giá trị khác nhau).
- Dù bảng có `32.768` ô: nếu chỉ xét riêng phép cộng `ord(ch)` (chưa chia `% 8`) thì tối đa chỉ **`46` ô** có thể nhận dữ liệu; còn với dòng `return h % 8` của mã hiện tại thì tối đa chỉ **`8` ô** (`0..7`) từng được dùng.

## 3. Dòng làm các ô từ 8 trở đi luôn rỗng

- Dòng `return h % 8` (dòng 17) ép cứng mẫu số chia lấy dư là `8`, nên kết quả chỉ có thể từ `0` đến `7` dù `_capacity` lớn hơn bao nhiêu; các ô từ `8` trở đi luôn rỗng.
- Sửa thành chia lấy dư theo số ô hiện có của bảng (`self._capacity`) và nhân `31` theo đặc tả:

```python
    def _index(self, code):
        h = 0
        for ch in code:
            h = h * 31 + ord(ch)
        return h % self._capacity
```

## 4. Chạy tay hàm băm đúng (h % 16)

Với `h = (h * 31 + ord(ch)) % 16` (lấy dư ở mỗi bước cho gọn vì phép nhân/cộng đồng dư theo mod 16):

| Ký tự | `ord(ch)` | `h % 16` của `TX1001` | `h % 16` của `TX1010` |
|---|---|---|---|
| `'T'` | `84` | `4` | `4` |
| `'X'` | `88` | `(4 * 31 + 88) % 16 = 4` | `4` |
| `'1'` | `49` | `(4 * 31 + 49) % 16 = 13` | `13` |
| `'0'` | `48` | `(13 * 31 + 48) % 16 = 3` | `3` |
| `'0'` / `'1'` | `48` / `49` | `(3 * 31 + 48) % 16 = 13` | `(3 * 31 + 49) % 16 = 14` |
| `'1'` / `'0'` | `49` / `48` | `(13 * 31 + 49) % 16 = 4` | `(14 * 31 + 48) % 16 = 2` |

- `TX1001` vào ô **`4`**, còn `TX1010` vào ô **`2`**: **hai mã không còn chung ô nữa**.

## 5. Ô dài nhất với 20.000 tài xế, trước và sau khi sửa

Chạy thử với `20.000` tài xế (`TX00000`..`TX19999`) trên bảng `32.768` ô:

| Phiên bản | Số ô đang dùng | Ô dài nhất | Số cặp so sánh trung bình khi `get` tìm thấy |
|---|---|---|---|
| Mã hiện tại | `8` | `2.506` cặp | `~1.250,5` cặp (không thấy: `2.500` cặp) |
| Sau khi sửa | `7.982` | `7` cặp | `~2,24` cặp (trên ô có khóa; trung bình mỗi ô `~0,61` cặp) |

## 6. Tính đúng hay tốc độ

- `put` và `get` vẫn trả đúng tên vì kỹ thuật **chaining** lưu toàn bộ cặp `[code, name]` vào cùng một list của ô đó và duyệt tuyến tính kiểm tra `pair[0] == code`. Miễn `_index(code)` trả kết quả nhất quán cho cùng một `code`, `get` luôn tìm đúng ô mà `put` đã ghi.
- Vì vậy lỗi hàm băm không làm sai kết quả mà ảnh hưởng trực tiếp tới **tốc độ** (suy giảm từ `O(1)` trung bình xuống `O(n)` khi hàng nghìn tài xế dồn vào vài ô).

## 7. Tăng số ô mà quên sửa dòng return

- Nếu tăng `_capacity` từ `16` lên `32` nhưng vẫn quên sửa `return h % 8` (hoặc quên đổi số cứng `16` thành `self._capacity`), chỉ số trả về vẫn chỉ nằm trong `0..7` (hoặc `0..15`), nên **16 ô mới (`16..31`) sẽ hoàn toàn trống rỗng**, không giảm được va chạm và tốn bộ nhớ vô ích.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hai mã hoán vị chữ số (bảng 16 ô): `_index("TX1001")`, `_index("TX1010")` | Hai chỉ số khác nhau (`4` và `2`) | `4` và `2` |
| Mã có chỉ số lớn hơn 8 (bảng 16 ô): `_index("TX1009")` | `12` (`> 8`) | `12` |
| Mã không có trong bảng: `table.get("TX9999", "không có")` | `"không có"` | `"không có"` |
| Cập nhật tên của mã đã có: `put("TX1001", "An")`, `put("TX1001", "An (ca tối)")` | `get("TX1001") == "An (ca tối)"`, `_size == 1` | `"An (ca tối)"`, `_size == 1` |
