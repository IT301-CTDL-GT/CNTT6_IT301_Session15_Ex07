# Phân tích lỗi: bảng Flash Sale

## 1. Chạy tay khi thêm 89

Ban đầu, `board = [49, 79, 99, 99, 149]`. Sau `append(89)`, danh sách là
`[49, 79, 99, 99, 149, 89]` và `j = 4`.

| `j` | So sánh trong mã cũ | Kết quả | Thao tác |
|---:|---|---|---|
| 4 | `149 >= 89` | Đúng | Dịch 149 từ ô 4 sang ô 5, giảm `j` còn 3 |
| 3 | `99 >= 89` | Đúng | Dịch 99 từ ô 3 sang ô 4, giảm `j` còn 2 |
| 2 | `99 >= 89` | Đúng | Dịch 99 từ ô 2 sang ô 3, giảm `j` còn 1 |
| 1 | `79 >= 89` | Sai | Dừng vòng lặp |

Giá 89 được đặt vào ô `j + 1 = 2`, nên bảng thành
`[49, 79, 89, 99, 99, 149]`. Hàm cũ trả về `j`, tức `1`, thấp hơn ô mới một vị trí.

## 2. Vì sao thêm 29 không đưa được món lên đầu?

Với bảng ban đầu và giá 29, vòng lặp dịch 149, hai món 99 và món 79 sang phải.
Sau lần dịch món 79, `j` giảm từ 1 xuống 0. Điều kiện `j > 0` lúc này sai, nên
mã không xét món 49 ở ô 0. Giá 29 được đặt ở ô 1, tạo ra
`[49, 29, 79, 99, 99, 149]`, vẫn chưa tăng dần.

Điều kiện phải cho phép `j == 0`: dùng `j >= 0` để kiểm tra cả phần tử đầu tiên.

## 3. Thêm 99 khi đã có hai món cùng giá

Theo đúng kịch bản, sau khi thêm 89, bảng là
`[49, 79, 89, 99, 99, 149]`. Thêm 99 bằng mã cũ sẽ đặt món mới ở ô 3,
trước hai món 99 đã có; hàm trả về 2. Theo quy tắc “shop đăng trước đứng trước”,
món mới phải ở ô 5, sau cả hai món 99 cũ.

Dòng `while j > 0 and board[j] >= price` gây ra khác biệt về thứ tự: `>=` khiến
các món bằng giá cũng bị dịch. Chỉ dùng `>` để dịch các món đắt hơn giá mới.

## 4. Vị trí trả về và bảng trống

Dòng `return j` trả về ô ngay trước món mới. Món mới luôn được đặt ở `j + 1`,
nên hàm phải trả về `j + 1`.

Với bảng trống, sau khi thêm 59 thì `j = -1`; vòng lặp không chạy, giá được đặt
ở ô 0. Mã cũ trả về `j`, tức `-1`, dù bảng đã đúng là `[59]`. Đây cũng là hậu
quả của lỗi trả về lệch một ô, không phải một lỗi thuật toán riêng.

## 5. Các lỗi và dữ liệu nhỏ nhất làm lộ lỗi

Có **3 lỗi trong logic cũ**:

| Lỗi | Nguyên nhân | Dữ liệu nhỏ nhất làm lộ |
|---|---|---|
| Không dịch được món mới lên trước phần tử đầu | `j > 0` bỏ qua ô 0 | `[49]`, thêm `29`: kết quả cũ thành `[49, 29]` thay vì `[29, 49]` |
| Món mới cùng giá bị đưa lên trước món cũ | Dùng `>=` thay vì `>` | `[49, 99]`, thêm `99`: món mới bị đặt trước món 99 cũ; cần phân biệt món bằng mã shop để thấy thứ tự |
| Vị trí trả về sai một ô | Trả về `j` thay vì `j + 1` | `[]`, thêm `59`: trả `-1` thay vì `0` |

## 6. Số phép so sánh khi chèn vào bảng có n phần tử

- Nhiều nhất **n phép so sánh**: giá mới nhỏ hơn mọi giá trong bảng, nên phải
  kiểm tra và dịch cả n phần tử.
- Ít nhất **1 phép so sánh** nếu `n >= 1`: giá mới bằng hoặc lớn hơn phần tử cuối,
  nên so sánh đầu tiên xác nhận có thể dừng. Với bảng rỗng (`n = 0`), không có
  phép so sánh nào.

## 7. So với sắp xếp lại toàn bộ bảng

Vì bảng đã tăng dần, chèn một lượt chỉ kiểm tra từ cuối bảng về đến vị trí cần
đặt món mới. Cách này tốn tối đa n phép so sánh, thay vì chạy insertion sort lại
trên cả bảng và kiểm tra lại thứ tự của các món đã được sắp xếp. Nếu món mới đắt
nhất, lượt chèn chỉ cần một phép so sánh; còn sắp xếp lại cả bảng vẫn phải duyệt
qua các phần tử trước đó.

## 8. Bộ dữ liệu thử

Mỗi trường hợp dưới đây được chạy độc lập trên bảng ban đầu:

| Trường hợp | Bảng và giá thêm | Vị trí mong đợi | Kết quả chạy thật |
|---|---|---:|---|
| Bảng trống | `[]`, thêm `59` | 0 | Vị trí 0, `[59]` |
| Giá rẻ nhất | `[49, 79, 99]`, thêm `29` | 0 | Vị trí 0, `[29, 49, 79, 99]` |
| Giá đắt nhất | `[49, 79, 99]`, thêm `149` | 3 | Vị trí 3, `[49, 79, 99, 149]` |
| Giá trùng | `[49, 79, 99, 99, 149]`, thêm `99` | 4 | Vị trí 4, `[49, 79, 99, 99, 99, 149]` |
| Giá ở giữa | `[49, 79, 99, 149]`, thêm `89` | 2 | Vị trí 2, `[49, 79, 89, 99, 149]` |

Kịch bản chạy thử trong `flash_sale.py` cũng cho đúng các vị trí `2, 5, 0, 8`
và `0` với bảng trống. Bộ kiểm thử: **5 passed**.
