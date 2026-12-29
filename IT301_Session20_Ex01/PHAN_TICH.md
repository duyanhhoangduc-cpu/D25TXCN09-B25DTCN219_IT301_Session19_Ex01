# Phân tích lỗi

## cây chia và trộn

Mã hiện tại chia theo vị trí, giữ nguyên thứ tự giờ ở đầu vào

```text
[101,108,102,103,110,105]
├─ [101,108,102]
│  ├─ [101]
│  └─ [108,102] → trộn thành [108,102]
│  → trộn thành [101,108,102]
└─ [103,110,105]
   ├─ [103]
   └─ [110,105] → trộn thành [110,105]
   → trộn thành [103,110,105]
trộn hai nửa → [103,101,110,108,105,102]
```

Các số trên là mã FT, giá lần lượt theo dữ liệu đề bài. Ở lần trộn cuối, FT103 bị đưa lên trước FT101. So sánh giá 250 với 250, điều kiện `<` sai nên mã lấy phần tử bên phải là FT103

## tính ổn định và nguyên nhân

Xếp ổn định nghĩa là các phần tử có cùng khóa vẫn giữ thứ tự ban đầu. Danh sách ban đầu theo giờ nên cần điều này trong vòng trộn: khi khóa bằng nhau phải lấy bên trái trước. Đổi `<` thành `<=` để giữ FT101 trước FT103

Nếu các chuyến khác giá nhau thì không có khóa bằng nhau để đổi chỗ, vì vậy lỗi này không lộ ra

## k âm và sorted

`ranked[:-1]` lấy mọi phần tử trừ phần tử cuối, nên k = -1 vẫn ra 5 chuyến. Với k = 0, `ranked[:0]` là list rỗng. Cần kiểm tra `k <= 0` trong `cheapest` trước khi cắt list

`sorted(trips, key=lambda t: t[1])` cũng giữ thứ tự ban đầu khi khóa bằng nhau vì sorted của Python là ổn định. Nhưng yêu cầu bài là sửa merge sort, không thay bằng sorted

## độ phức tạp

Merge sort chạy O(n log n), bộ nhớ phụ O(n). `cheapest` thêm list kết quả tối đa O(n), nên tổng vẫn O(n). Nếu k rất nhỏ có thể dùng heap để giữ lại k chuyến rẻ nhất, khi so giá bằng nhau dùng thứ tự ban đầu để chuyến sớm hơn đứng trước

## bốn bộ dữ liệu thử

Đã chạy các trường hợp sau sau khi sửa

| Dữ liệu | Kết quả mong đợi | Kết quả chạy |
|---|---|---|
| Sáu chuyến đề bài, k = 0 | `[]` | `[]` |
| A giá 300, B giá 200, k = 5 | `['B', 'A']` | `['B', 'A']` |
| List rỗng, k = 3 | `[]` | `[]` |
| A, B, C cùng giá, theo thứ tự giờ | `['A', 'B', 'C']` | `['A', 'B', 'C']` |