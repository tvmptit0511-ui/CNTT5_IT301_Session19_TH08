# Phân tích lỗi: chèn đơn vào lịch lấy hàng

## 1. Chạy tay upper_position(times, "09:00"), mã hiện tại

Với list giờ ban đầu `times = ["08:00", "08:30", "09:00", "09:00", "10:30"]` (`len(times) = 5`) và `t = "09:00"`, mã hiện tại (`while lo < hi:` và `if times[mid] >= t:`), khởi tạo `lo = 0`, `hi = 4`, `ket_qua = 5`:

| Vòng | lo | hi | mid | times[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 4 | 2 | `"09:00"` | 2 | `"09:00" >= "09:00"` (đúng) → `ket_qua = 2`, `hi = 1` |
| 2 | 0 | 1 | 0 | `"08:00"` | 2 | `"08:00" >= "09:00"` (sai) → `lo = 1` |
| Dừng | 1 | 1 | — | — | 2 | `lo < hi` (`1 < 1`) sai → thoát vòng lặp (chỉ số `1` chưa xét) |

- **Kết quả mã hiện tại trả về**: `2`.
- **Kết quả đúng phải là**: `4` (đứng sau hai đơn `"09:00"` ở chỉ số `2`, `3` và trước đơn `"10:30"` ở chỉ số `4`).

## 2. Lỗi làm đơn mới chen lên trước

- **Dòng điều kiện gây lỗi**: Dòng 8 (`if times[mid] >= t:`). Vì dùng dấu `>=`, ngay cả khi `times[mid] == t`, hàm vẫn cập nhật `ket_qua = mid` rồi thu hẹp sang trái (`hi = mid - 1`) để tìm phần tử đầu tiên `>= t`, khiến đơn mới chen lên **trước** các đơn cùng giờ đã đặt.
- **Hàm hiện tại đang tính kiểu gì**: Đang tính vị trí chèn kiểu **`bisect_left`** (chèn trước các phần tử bằng `t`). Để tuân thủ quy định "cùng giờ đơn đặt sau đứng sau", hàm phải tính kiểu **`bisect_right`**, tức điều kiện phải là `if times[mid] > t:`.

## 3. Lỗi thứ hai (chỉ sửa dấu so sánh, đặt GH106)

Nếu chỉ sửa dòng 8 thành `if times[mid] > t:` và vẫn giữ dòng 6 là `while lo < hi:`, chạy tay đặt `GH106` lúc `t = "09:00"` trên `times = ["08:00", "08:30", "09:00", "09:00", "10:30"]` (`lo = 0`, `hi = 4`, `ket_qua = 5`):

| Vòng | lo | hi | mid | times[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 4 | 2 | `"09:00"` | 5 | `"09:00" > "09:00"` (sai) → `lo = 3` |
| 2 | 3 | 4 | 3 | `"09:00"` | 5 | `"09:00" > "09:00"` (sai) → `lo = 4` |
| Dừng | 4 | 4 | — | — | 5 | `lo < hi` (`4 < 4`) sai → thoát vòng lặp |

- **Vòng lặp dừng khi nào**: Khi `lo == hi == 4` (vì điều kiện `lo < hi` không thỏa mãn khi đoạn còn đúng 1 phần tử).
- **Phần tử chưa được xét**: `times[4] = "10:30"` (đơn `GH105`) — đúng phần tử đầu tiên lớn hơn `"09:00"`.
- **Hàm trả về gì**: Trả về `5` (`ket_qua` khởi tạo ban đầu là `len(times)`), khiến `GH106` (09:00) nhảy ra **sau** đơn `GH105` (10:30), làm sai thứ tự giờ.
- **Lỗi thứ hai**: Dòng 6 (`while lo < hi:`) thiếu dấu `=`; phải sửa thành `while lo <= hi:` để xét nốt trường hợp đoạn còn một phần tử.

## 4. Vì sao đơn 07:30 vẫn đúng

Khi đặt `GH107` lúc `"07:30"` (sau khi `GH106` đã vào lịch ở vị trí 2, lúc này `times = ["08:00", "08:30", "09:00", "09:00", "09:00", "10:30"]`):

1. **Không bị ảnh hưởng bởi lỗi `>=`**: `"07:30"` nhỏ hơn hẳn mọi giờ trong lịch, không trùng phần tử nào, nên kết quả so sánh `times[mid] >= "07:30"` và `times[mid] > "07:30"` là giống hệt nhau.
2. **Không rơi vào trường hợp bỏ sót của `lo < hi`**:
   - Vòng 1 (`lo = 0, hi = 5`): `mid = 2` (`"09:00" >= "07:30"`) → `ket_qua = 2`, `hi = 1`.
   - Vòng 2 (`lo = 0, hi = 1`): vì phép chia nguyên làm tròn xuống, `mid = (0 + 1) // 2 = 0` (`"08:00" >= "07:30"`) → `ket_qua = 0`, `hi = -1` rồi dừng.
   - Phần tử ở chỉ số `0` đã kịp được kiểm tra khi `lo < hi` (`0 < 1`) nên hàm vẫn trả đúng `0`. (Tuy nhiên, nếu lịch chỉ có 1 đơn, ví dụ `["08:00"]`, lỗi `lo < hi` sẽ bỏ qua chỉ số `0` và trả sai là `1`).

## 5. Chạy tay bản đã sửa (t = "10:30")

Sau khi sửa cả hai lỗi (`while lo <= hi:` và `if times[mid] > t:`), trước lần đặt `GH109`, lịch đã có 8 đơn sau khi chèn lần lượt `GH106` (vị trí 4), `GH107` (vị trí 0), `GH108` (vị trí 7):

`times = ["07:30", "08:00", "08:30", "09:00", "09:00", "09:00", "10:30", "11:00"]` (`len = 8`).

Khởi tạo: `lo = 0`, `hi = 7`, `ket_qua = 8`:

| Vòng | lo | hi | mid | times[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 7 | 3 | `"09:00"` | 8 | `"09:00" > "10:30"` (sai) → `lo = 4` |
| 2 | 4 | 7 | 5 | `"09:00"` | 8 | `"09:00" > "10:30"` (sai) → `lo = 6` |
| 3 | 6 | 7 | 6 | `"10:30"` | 8 | `"10:30" > "10:30"` (sai) → `lo = 7` |
| 4 | 7 | 7 | 7 | `"11:00"` | 7 | `"11:00" > "10:30"` (đúng) → `ket_qua = 7`, `hi = 6` |
| Dừng | 7 | 6 | — | — | 7 | `lo <= hi` (`7 <= 6`) sai → trả về `7` |

Hàm trả về `7`: `GH109` (`10:30`) đứng ngay sau `GH105` (`10:30`, chỉ số 6) và ngay trước `GH108` (`11:00`, chuyển sang chỉ số 8).

## 6. Độ phức tạp của book

Với $n = \text{len}(\text{slots})$:

- **Dựng list giờ** (`times = [s[0] for s in slots]`): duyệt qua toàn bộ $n$ phần tử ⇒ **$O(n)$** thời gian (và $O(n)$ bộ nhớ phụ).
- **Tìm vị trí** (`upper_position(times, time)`): tìm kiếm nhị phân ⇒ **$O(\log n)$** thời gian, $O(1)$ bộ nhớ phụ.
- **Chèn phần tử** (`slots.insert(i, (time, code))`): phải dịch các phần tử từ vị trí `i` đến cuối list sang phải 1 vị trí ⇒ **$O(n)$** trong trường hợp xấu nhất và trung bình ($O(1)$ khi chèn ở cuối).
- **Tổng thời gian của `book`**: $O(n) + O(\log n) + O(n) = O(n)$.

**Đề xuất giảm chi phí dựng list giờ mỗi lần**:
- So sánh trực tiếp trường giờ trong `slots` (truy cập `slots[mid][0] > time` ngay trong hàm tìm kiếm nhị phân) thay vì trích xuất ra list `times` mới mỗi lần gọi `book`. Nhờ vậy loại bỏ hoàn toàn bước duyệt $O(n)$ và $O(n)$ bộ nhớ tạm để dựng list giờ.
- (Hoặc nếu vẫn giữ hàm `upper_position(times, t)` nhận list chuỗi, có thể lưu song song một list `times` bên ngoài và cập nhật `times.insert(i, time)` cùng với `slots`, tránh phải duyệt lại toàn bộ `slots` để dựng list mới.)

## 7. Nếu đổi quy định

Nếu quy định đổi thành **"cùng giờ thì đơn đặt sau được lấy trước"** (chèn trước các đơn cùng giờ, kiểu `bisect_left`), chỉ cần sửa **dòng 8** trong `upper_position`:
- Đổi `if times[mid] > t:` thành `if times[mid] >= t:`
- Vẫn **giữ nguyên** dòng 6 là `while lo <= hi:` để luôn xét đủ khi đoạn chỉ còn 1 phần tử.

## 8. Bộ dữ liệu thử

(Với `times = ["08:00", "08:30", "09:00", "09:00", "10:30"]`)

| Bộ dữ liệu | Dữ liệu gọi hàm | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| 1. Lịch rỗng | `upper_position([], "09:00")`; `book([], "09:00", "A")` | `0`; `0` (`[("09:00", "A")]`) | `0`; `0` (`[("09:00", "A")]`) |
| 2. Giờ trùng | `upper_position(times, "09:00")` | `4` | `4` |
| 3. Sớm hơn mọi đơn | `upper_position(times, "07:30")` | `0` | `0` |
| 4. Muộn hơn mọi đơn | `upper_position(times, "11:00")` | `5` | `5` |
| 5. Trùng đơn cuối | `upper_position(times, "10:30")`; `upper_position(["09:00"], "09:00")` | `5`; `1` | `5`; `1` |
