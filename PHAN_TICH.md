# Phân tích và thiết kế: bảng giá Bách Hóa Xanh

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem bảng giá** | Chọn `1` (chuỗi) | Danh sách mặt hàng xếp tăng dần theo giá (cùng giá thì theo tên) định dạng `<stt>. <tên> - <giá> đ/kg`. List gốc giữ nguyên thứ tự nhập hàng. | Bẫy 3 (cùng giá): xếp ổn định theo tên. Bẫy 4: không sửa list gốc. |
| **2. Thêm mặt hàng** | Chọn `2`; `name` (chuỗi), `price_text` (chuỗi) | `Đã thêm <tên đã bỏ khoảng trắng hai đầu>` và thêm cặp `[tên, giá]` vào cuối list gốc. | Bẫy 1 (tên trùng không phân biệt hoa thường): `Lỗi: Mặt hàng đã có: <tên>`<br>Tên rỗng/chỉ khoảng trắng: `Lỗi: Tên mặt hàng không được để trống`<br>Bẫy 2 (giá sai: `<1000`, `>500000`, số thực, số âm, chữ, rỗng): `Lỗi: Giá phải là số nguyên từ 1000 đến 500000` |
| **3. Đổi giá** | Chọn `3`; `name` (chuỗi), `price_text` (chuỗi) | `Đã đổi giá <tên gốc>: <giá cũ> -> <giá mới>` và cập nhật giá của mặt hàng đó trong list gốc. | Bẫy 1 (không tìm thấy tên): `Lỗi: Không có mặt hàng <tên>`<br>Bẫy 2 (giá sai): `Lỗi: Giá phải là số nguyên từ 1000 đến 500000` |
| **4. Xem k món rẻ nhất** | Chọn `4`; `k_text` (chuỗi) | `k` mặt hàng có giá thấp nhất (xếp tăng dần theo giá, cùng giá theo tên). | `k` không phải số nguyên hoặc `k < 1` hoặc `k > n`: `Lỗi: Số mặt hàng phải từ 1 đến <n>` |
| **5. Thoát** | Chọn `5` (chuỗi) | `Đang có <n> mặt hàng. Tạm biệt!` và kết thúc chương trình. | Menu nhập ngoài `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
Bắt đầu
Khởi tạo items = make_items()
Lặp vô hạn:
    In menu chính (show_menu)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    Nếu choice == "1":
        Gọi rows = sort_by_price(items)
        In danh sách bằng show_rows(rows)
    Ngược lại nếu choice == "2":
        Đọc name, price_text
        Thử:
            added_name = add_item(items, name, price_text)
            In "Đã thêm " + added_name
        Bắt ValueError as error:
            In "Lỗi: " + str(error)
    Ngược lại nếu choice == "3":
        Đọc name, price_text
        Thử:
            real_name, old_price, new_price = update_price(items, name, price_text)
            In "Đã đổi giá {real_name}: {old_price} -> {new_price}"
        Bắt ValueError as error:
            In "Lỗi: " + str(error)
    Ngược lại nếu choice == "4":
        Đọc k_text
        Thử:
            rows = cheapest(items, k_text)
            In danh sách bằng show_rows(rows)
        Bắt ValueError as error:
            In "Lỗi: " + str(error)
    Ngược lại nếu choice == "5":
        In "Đang có {len(items)} mặt hàng. Tạm biệt!"
        Thoát vòng lặp
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
Kết thúc
```

## 3. Selection sort trên bản chép: giải thuật, lưu đồ, chạy tay

### Giải thuật từng bước
- **B1**: Tạo bản chép sâu từng cặp `[tên, giá]`: `result = [[name, price] for name, price in items]`, lấy `n = len(result)`.
- **B2**: Lặp `i` từ `0` đến `n - 2`:
  - **B3**: Gán `min_idx = i`, lưu `min_price = result[i][1]` và `min_name = result[i][0].lower()`.
  - **B4**: Lặp `j` từ `i + 1` đến `n - 1`:
    - Nếu `cur_price < min_price` hoặc (`cur_price == min_price` và `cur_name < min_name`):
      - Cập nhật `min_idx = j`, `min_price = cur_price`, `min_name = cur_name`.
  - **B5**: Nếu `min_idx != i`, hoán đổi `result[i]` và `result[min_idx]`.
- **B6**: Trả về `result`.

### Lưu đồ (Flowchart)
```text
[Bắt đầu]
    |
    v
[Chép từng cặp: result = [[name, price] for name, price in items]]
[n = len(result); i = 0]
    |
    v
<i < n - 1 ?> ---(Không)---> [Trả về result] ---> [Kết thúc]
    | (Có)
    v
[min_idx = i; j = i + 1]
    |
    v
<j < n ?> ---(Không)---> <min_idx != i ?> ---(Có)---> [Hoán đổi result[i], result[min_idx]]
    | (Có)                       | (Không)                    |
    v                            +----------------------------+
<(giá[j], tên[j].lower())        |
  < (giá[min], tên[min].lower())?>
    | (Có)             | (Không)
    v                  |
[min_idx = j]          |
    |                  |
    +------------------+
    v
[j = j + 1] ---> (quay lại <j < n ?>)
                 (sau hoán đổi: [i = i + 1] ---> quay lại <i < n - 1 ?>)
```

### Chạy tay trên 5 mặt hàng mẫu
Dữ liệu ban đầu: `[["Cải ngọt", 18000], ["Cà chua", 25000], ["Hành lá", 8000], ["Khoai tây", 32000], ["Cà rốt", 22000]]`

- **Lượt 1 (`i = 0`)**: Tìm nhỏ nhất trong `[0..4]` → `"Hành lá" (8000)` tại `j = 2`. Hoán đổi vị trí `0` và `2`:
  `[["Hành lá", 8000], ["Cà chua", 25000], ["Cải ngọt", 18000], ["Khoai tây", 32000], ["Cà rốt", 22000]]`
- **Lượt 2 (`i = 1`)**: Tìm nhỏ nhất trong `[1..4]` → `"Cải ngọt" (18000)` tại `j = 2`. Hoán đổi vị trí `1` và `2`:
  `[["Hành lá", 8000], ["Cải ngọt", 18000], ["Cà chua", 25000], ["Khoai tây", 32000], ["Cà rốt", 22000]]`
- **Lượt 3 (`i = 2`)**: Tìm nhỏ nhất trong `[2..4]` → `"Cà rốt" (22000)` tại `j = 4`. Hoán đổi vị trí `2` và `4`:
  `[["Hành lá", 8000], ["Cải ngọt", 18000], ["Cà rốt", 22000], ["Khoai tây", 32000], ["Cà chua", 25000]]`
- **Lượt 4 (`i = 3`)**: Tìm nhỏ nhất trong `[3..4]` → `"Cà chua" (25000)` tại `j = 4`. Hoán đổi vị trí `3` và `4`:
  `[["Hành lá", 8000], ["Cải ngọt", 18000], ["Cà rốt", 22000], ["Cà chua", 25000], ["Khoai tây", 32000]]`

## 4. Số phép so sánh
- Với `n` mặt hàng, vòng lặp ngoài chạy `i = 0 .. n - 2`, vòng lặp trong luôn quét hết từ `i + 1` đến `n - 1`.
- Tổng số phép so sánh luôn bằng:
  $$(n - 1) + (n - 2) + \dots + 1 = \frac{n(n - 1)}{2} \in O(n^2)$$
- Với $n = 5$: $5 \times 4 / 2 = 10$ phép so sánh.
- Với $n = 2000$: $2000 \times 1999 / 2 = 1{,}999{,}000$ phép so sánh.
- **Vì sao Selection sort tốn như nhau dù bảng đã gần xếp xong?** Vì thuật toán không có điều kiện dừng sớm khi đoạn còn lại đã có thứ tự; ở mỗi lượt `i`, nó bắt buộc phải duyệt qua toàn bộ `n - 1 - i` phần tử phía sau để chắc chắn tìm được phần tử nhỏ nhất.

## 5. Chép từng cặp
- Nếu chỉ chép list ngoài (`items.copy()` hoặc `items[:]`), đó chỉ là **shallow copy** (bản chép nông): các phần tử con `[tên, giá]` bên trong bản chép và bản gốc vẫn dùng chung cùng một địa chỉ ô nhớ (reference).
- Khi đó, nếu ta lấy bảng giá đã xếp `sorted_items` ra giữ lại, rồi sau đó thực hiện đổi giá một mặt hàng trong `items` gốc (ví dụ `items[idx][1] = new_price`), thì giá trong `sorted_items` cũng bị thay đổi theo, làm hỏng tính độc lập của dữ liệu.
- Việc chép từng cặp `[[name, price] for name, price in items]` tạo ra các đối tượng list con hoàn toàn mới, đảm bảo bảng gốc và bảng đã xếp độc lập tuyệt đối.