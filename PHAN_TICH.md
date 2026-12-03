# Phân tích và thiết kế: tra cứu giao dịch theo mã

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `find_transaction` | `codes`: `list[str]`, `target`: `str`, `index`: `int` (mặc định `0`) | `int`: chỉ số đầu tiên (`>= 0`) có mã khớp sau khi chuẩn hóa | - Bẫy 1 (thường/khoảng trắng): vẫn trả về chỉ số đúng.<br>- Bẫy 2 (trùng): trả về chỉ số xuất hiện đầu tiên.<br>- Bẫy 3 (`codes` rỗng) / không thấy: `-1`.<br>- Bẫy 5 (600 dòng): trả về chỉ số đúng (tới `599`). |
| `count_matches` | `codes`: `list[str]`, `target`: `str`, `index`: `int` (mặc định `0`) | `int`: tổng số lần xuất hiện của `target` từ `index` trở đi | - Bẫy 1 (thường/khoảng trắng): đếm đủ số lần khớp.<br>- Bẫy 2 (trùng): trả về số lượng `>= 2`.<br>- Bẫy 3 (`codes` rỗng) / không thấy: `0`.<br>- Bẫy 5 (600 dòng): trả về số lần khớp chính xác. |
| `search_message` | `codes`: `list[str]`, `target`: `str` | `str`: `"Tìm thấy <MÃ> ở dòng <số_dòng>."` (dòng tính từ 1) | - Bẫy 1: in mã đã chuẩn hóa.<br>- Bẫy 2 (trùng): `"Tìm thấy <MÃ> ở dòng <dòng_đầu> (mã xuất hiện <k> lần, cần kiểm tra trùng)."`<br>- Bẫy 3 (`codes` rỗng) / không thấy: `"Không tìm thấy giao dịch <MÃ>."`<br>- Bẫy 4 (`target` trống/chỉ khoảng trắng): `"Mã giao dịch trống, vui lòng nhập lại."` |

## 2. Ba câu hỏi kiểm tra

| Câu hỏi | find_transaction | count_matches |
|---|---|---|
| Cơ sở | Khi `index >= len(codes)` (đã duyệt hết danh sách mà không tìm thấy) trả về `-1`; hoặc khi `normalize(codes[index]) == normalize(target)` (tìm thấy ngay phần tử đầu tiên khớp) thì trả về `index` luôn. | Khi `index >= len(codes)` (đã duyệt hết danh sách) trả về `0`. |
| Phần ghép | Nếu phần tử tại `index` chưa khớp, kết quả chính là kết quả tìm kiếm trên phần còn lại từ `index + 1`: `find_transaction(codes, target, index + 1)`. | Lấy `1` (nếu `normalize(codes[index]) == normalize(target)`) hoặc `0` (nếu không khớp), cộng với kết quả đếm của phần còn lại `count_matches(codes, target, index + 1)`. |
| Tiến về cơ sở | Mỗi lần gọi đệ quy, `index` tăng thêm `1` (`index + 1`), tiến dần tới `len(codes)` (hoặc dừng sớm ngay khi gặp phần tử khớp). | Mỗi lần gọi đệ quy, `index` tăng thêm `1` (`index + 1`), chắc chắn đạt tới `len(codes)`. |

## 3. Cắt list và truyền vị trí

| Cách | Số phần tử bị sao chép với n giao dịch |
|---|---|
| `codes[1:]` | $\frac{n(n - 1)}{2}$ phần tử (lần 1 sao chép $n-1$ phần tử, lần 2 sao chép $n-2$, ..., lần cuối $0$ phần tử; độ phức tạp bộ nhớ phụ và thời gian tạo bản sao là $O(n^2)$). |
| `index` | $0$ phần tử (chỉ truyền tham chiếu tới danh sách gốc và tăng biến số nguyên `index`, không tạo bất kỳ bản sao danh sách nào). |

## 4. Chạy tay find_transaction(["A", "B", "C"], "C")

- **Chiều đi xuống (gọi đệ quy):**
  1. `find_transaction(["A", "B", "C"], "C", index=0)`: `index = 0 < 3`, `"A" != "C"` $\rightarrow$ gọi `find_transaction(..., index=1)`.
  2. `find_transaction(["A", "B", "C"], "C", index=1)`: `index = 1 < 3`, `"B" != "C"` $\rightarrow$ gọi `find_transaction(..., index=2)`.
  3. `find_transaction(["A", "B", "C"], "C", index=2)`: `index = 2 < 3`, `"C" == "C"` $\rightarrow$ chạm trường hợp cơ sở, trả về `2`.
- **Chiều quay lên (trả kết quả):**
  - Lời gọi `index=2` trả về `2` cho `index=1`.
  - Lời gọi `index=1` trả về `2` cho `index=0`.
  - Lời gọi `index=0` trả về kết quả cuối cùng là `2`.

## 5. Call stack khi tìm ở dòng 600;