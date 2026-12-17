
# PHÂN TÍCH - PHÚC LONG SHIFT SALES CLI

## 1. Phân tích Input / Output

### Chức năng 1: Xem thực đơn

**Input:**
- Người dùng chọn chức năng 1.

**Output:**
- Hiển thị mã món.
- Hiển thị tên món.
- Hiển thị giá tiền.

**Trường hợp đặc biệt:**
- Thực đơn có sẵn nên không cần nhập dữ liệu.
- Các món được hiển thị theo thứ tự trong dict menu.

### Chức năng 2: Bán món

**Input:**
- Mã món.
- Số ly từ 1 đến 20.

**Xử lý:**
- Xóa khoảng trắng thừa bằng strip().
- Chuyển mã món thành chữ in hoa bằng upper().
- Kiểm tra mã món có trong menu không.
- Chuyển số ly thành số nguyên.
- Kiểm tra số ly nằm trong khoảng 1 đến 20.
- Cập nhật dict sales.

**Output:**
- Tên món.
- Tổng số ly món đó đã bán trong ca.

**Các trường hợp lỗi:**

| Input | Output |
|---|---|
| td02 | Được chuẩn hóa thành TD02 |
| " TD02 " | Được chuẩn hóa thành TD02 |
| XX99 | Không có món XX99 |
| 0 | Số ly phải từ 1 đến 20 |
| 21 | Số ly phải từ 1 đến 20 |
| -1 | Số ly phải từ 1 đến 20 |
| 2.5 | Số ly phải từ 1 đến 20 |
| hai | Số ly phải từ 1 đến 20 |
| Rỗng | Số ly phải từ 1 đến 20 |

Dữ liệu sai không được cập nhật vào sales.

### Chức năng 3: Thống kê ca

**Input:**
- Dict menu.
- Dict sales.

**Xử lý:**
- Duyệt thực đơn theo thứ tự.
- Lấy số ly đã bán của từng món.
- Tính doanh thu từng món = số ly × giá.
- Cộng doanh thu của tất cả món.

**Output:**
- Các món đã bán.
- Số ly từng món.
- Doanh thu từng món.
- Tổng doanh thu.

**Trường hợp đặc biệt:**
- Nếu chưa bán món nào, chỉ hiển thị:
  Tổng doanh thu: 0đ

### Chức năng 4: Món bán chạy nhất

**Input:**
- Dict menu.
- Dict sales.

**Xử lý:**
- Tìm số ly lớn nhất bằng max(sales.values()).
- Duyệt menu để lấy tên các món có số ly bằng số lớn nhất.

**Output:**
- Tên món bán chạy nhất.
- Số ly đã bán.

**Trường hợp đặc biệt:**
- Nếu ca chưa bán món nào:
  Ca này chưa bán món nào.
- Nếu nhiều món có số ly bằng nhau, hiển thị tất cả theo thứ tự thực đơn.

### Chức năng 5: Thoát

**Input:**
- Người dùng chọn 5.

**Output:**
- Đã chốt ca. Tạm biệt!
- Kết thúc chương trình.

---

## 2. Luồng hoạt động chương trình

1. Khởi tạo menu bằng make_menu().
2. Khởi tạo dict sales = {}.
3. Hiển thị menu chính.
4. Nhận lựa chọn của người dùng.
5. Xử lý theo chức năng:
   - 1: Hiển thị thực đơn.
   - 2: Nhập mã món và số ly, kiểm tra dữ liệu, cập nhật sales.
   - 3: Thống kê số ly và doanh thu.
   - 4: Tìm món bán chạy nhất.
   - 5: Thoát chương trình.
6. Nếu dữ liệu sai, thông báo lỗi và quay lại menu.
7. Lặp lại cho đến khi người dùng chọn 5.

---

## 3. Chạy tay Dict sales

Ban đầu:

```python
sales = {}
```

### Lần bán 1

Input:

```text
Mã món: td02
Số ly: 3
```

Chuẩn hóa mã món:

```text
td02 -> TD02
```

Cập nhật:

```python
sales["TD02"] = sales.get("TD02", 0) + 3
```

Kết quả:

```python
{"TD02": 3}
```

### Lần bán 2

Input:

```text
Mã món: XX99
Số ly: 1
```

Mã món không tồn tại trong menu.

Kết quả:

```python
{"TD02": 3}
```

Dict không thay đổi.

### Các lần bán tiếp theo

Ví dụ bán thêm:

```text
Mã món: CF03
Số ly: 3
```

Kết quả:

```python
{"TD02": 3, "CF03": 3}
```

Tiếp tục bán:

```text
Mã món: TD02
Số ly: 1
```

Kết quả:

```python
{"TD02": 4, "CF03": 3}
```

Bán thêm món có số ly sai, ví dụ CF03 với 25 ly:

- Báo lỗi: Số ly phải từ 1 đến 20.
- Dict không thay đổi.

Dict cuối cùng:

```python
{
    "TD02": 4,
    "CF03": 3
}
```

---

## 4. So sánh cách cũ và cách mới

### Cách cũ: Lưu từng lần bán bằng List

Ví dụ:

```python
sales = [
    ("TD02", 3),
    ("CF03", 3),
    ("TD02", 1)
]
```

Khi thống kê, chương trình phải duyệt danh sách bán để đếm số ly từng món.

Nếu có N lần bán và M món trong thực đơn:

- Mỗi lần bán: O(1) trung bình nếu append vào cuối list.
- Thống kê: O(N × M) nếu duyệt danh sách cho từng món.
- Bộ nhớ: O(N).

### Cách mới: Đếm ngay bằng Dict

Ví dụ:

```python
sales = {
    "TD02": 4,
    "CF03": 3
}
```

Khi bán:

```python
sales[code] = sales.get(code, 0) + qty
```

Độ phức tạp:

- Mỗi lần bán: O(1) trung bình.
- Thống kê: O(M).
- Tìm món bán chạy nhất: O(K + M), với K là số món đã bán.
- Bộ nhớ: O(K).

### Bảng so sánh

| Tiêu chí | List cũ | Dict mới |
|---|---|---|
| Lưu dữ liệu | Từng lần bán | Tổng số ly từng món |
| Ghi nhận bán | O(1) | O(1) trung bình |
| Thống kê | O(N × M) | O(M) |
| Tìm món bán chạy | Phải đếm lại | O(K + M) |
| Bộ nhớ | O(N) | O(K) |

Trong đó:
- N: Số lần bán.
- M: Số món trong thực đơn.
- K: Số món thực tế đã bán.

### Kết luận

Sử dụng Dict giúp chương trình đếm số ly ngay tại thời điểm bán, không cần lưu từng giao dịch rồi đếm lại cuối ca.

Với 100.000 lần bán, cách mới tiết kiệm bộ nhớ và giúp thống kê nhanh hơn đáng kể.

Đây là phương pháp Frequency Counting (đếm tần suất) trong Python.
