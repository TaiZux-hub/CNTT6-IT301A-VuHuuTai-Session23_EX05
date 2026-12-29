# Phân tích lỗi `find_two_deposits`

`amounts = [900, 350, 1250, 600, 350, 800]`

## 1. Chạy tay mã cũ, khoản chuyển 700

| Vòng | j | amounts[j] | `seen` lúc tra | need | Kết quả tra |
|---|---|---|---|---|---|
| 1 | 0 | 900 | `[900]` | -200 | không có |
| 2 | 1 | 350 | `[900, 350]` | 350 | có, `seen.index(350) = 1` |

Hàm trả `((1, 1), 2)`: đơn 1 ghép với chính nó.

## 2. Ghép đơn với chính nó

Dòng `seen.append(amounts[j])` đứng **trước** lệnh tra, nên `seen` đã chứa khoản đang xét. Lỗi trái với thứ tự **B4 rồi mới B5** (tra trước, ghi sau).

Lỗi chỉ lộ khi `need == amounts[j]`, tức khoản đang xét bằng đúng một nửa khoản chuyển. Với 1500 (một nửa là 750) sổ không có đơn nào như vậy. Với 1600 (một nửa là 800) đơn 800 ở vị trí 5, nhưng hàm đã dừng ở `j = 2`.

## 3. Vì sao chạy quá lâu

`need in seen` trên list phải dò từng phần tử. Khi không khớp, vòng thứ j (tính từ 0) dò cả j + 1 phần tử, nên tổng số phép so là:

n(n + 1)/2 = 60.000 × 60.001 / 2 = **1.800.030.000**

(Nếu tra trước, ghi sau mà vẫn dùng list thì là n(n - 1)/2, vẫn khoảng 1,8 tỷ.)

Chỉ có một vòng `for`, nhưng `in` trên list là một vòng lặp ẩn chạy O(n), nên cả hàm là O(n²).

## 4. Vì sao ghi `seen[amounts[j]] = j`

Kết quả cần trả **vị trí trong sổ**. Khóa là số tiền để tra `need` trung bình O(1), giá trị là vị trí để lấy ngay `i`. Nếu chỉ ghi số tiền thì biết đơn cần tìm tồn tại nhưng không biết nó ở đâu.

## 5. Chạy tay sau khi sửa, khoản chuyển 700

| j | amounts[j] | `seen` lúc tra | need | Kết quả tra |
|---|---|---|---|---|
| 0 | 900 | `{}` | -200 | không có |
| 1 | 350 | `{900: 0}` | 350 | không có |
| 2 | 1250 | `{900: 0, 350: 1}` | -550 | không có |
| 3 | 600 | `{900: 0, 350: 1, 1250: 2}` | 100 | không có |
| 4 | 350 | `{900: 0, 350: 1, 1250: 2, 600: 3}` | 350 | có |

Hàm dừng ở `j = 4`, trả `((1, 4), 5)`.

## 6. Đơn trùng số tiền

Khi `j = 4`, `seen[350]` đang là **1**.

Nếu có ba đơn 350 và khoản chuyển là 700, hàm trả **hai đơn 350 đầu tiên theo sổ**, vì nó dừng ngay khi gặp đơn thứ hai.

Với khoản chuyển khác, `seen[350]` bị ghi đè bằng vị trí mới nhất. Ví dụ `[350, 350, 350, 1250]`, khoản 1600: hàm trả `(2, 3)`.

## 7. Độ phức tạp

Thời gian trung bình O(n), bộ nhớ phụ O(n).

Hai con trỏ cần sổ đã xếp. Xếp sổ tốn O(n log n) và làm mất vị trí gốc; muốn giữ vị trí phải lưu thêm cặp (số tiền, vị trí), tốn O(n) bộ nhớ. Bảng băm nhanh hơn về bậc và giữ được vị trí, đổi lại dùng thêm bộ nhớ.

## 8. Dữ liệu thử (chạy trên mã đã sửa)

| Trường hợp | amounts | Khoản chuyển | Mong đợi | Chạy thật |
|---|---|---|---|---|
| Sổ rỗng | `[]` | 1500 | `(None, 0)` | `(None, 0)` |
| Một đơn | `[900]` | 1800 | `(None, 1)` | `(None, 1)` |
| Hai đơn cùng số tiền | `[350, 350]` | 700 | `((0, 1), 2)` | `((0, 1), 2)` |
| Hai lần một đơn duy nhất | sổ 6 đơn | 1800 | `(None, 6)` | `(None, 6)` |
| Không có cặp | sổ 6 đơn | 100 | `(None, 6)` | `(None, 6)` |

Đo thêm: sổ 60.000 đơn không có cặp chạy khoảng 0,01 giây trên máy thử (giới hạn 2 giây).
