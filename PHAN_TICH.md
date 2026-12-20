# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Giả sử `L` là đối tượng list dùng chung duy nhất được tạo bởi `dict.fromkeys(districts, [])` (ban đầu `L = []`).

| Chuyến | groups sau chuyến |
| --- | --- |
| Khởi tạo | `{"Ba Đình": L, "Cầu Giấy": L, "Hai Bà Trưng": L}` với `L = []` |
| 1\. `("CX101", "Ba Đình")` | `L` thành `["CX101"]`; 3 quận đều trỏ tới `L` |
| 2\. `("CX102", "Cầu Giấy")` | `L` thành `["CX101", "CX102"]`; 3 quận đều trỏ tới `L` |
| 3\. `("CX103", "Ba Đình")` | `L` thành `["CX101", "CX102", "CX103"]`; 3 quận đều trỏ tới `L` |
| 4\. `("CX104", "Long Biên")` | `"Long Biên"` không có trong `groups` -> `groups["Khác"] = ["CX104"]` |
| 5\. `("CX105", "Cầu Giấy")` | `L` thành `["CX101", "CX102", "CX103", "CX105"]` |
| 6\. `("CX106", "Ba Đình")` | `L` thành `["CX101", "CX102", "CX103", "CX105", "CX106"]` |
| 7\. `("CX107", "Gia Lâm")` | `"Gia Lâm"` không có trong `groups` -> ghi đè `groups["Khác"] = ["CX107"]` |

* **Số đối tượng list khác nhau trong `groups`:** **2** đối tượng list (1 list `L` dùng chung cho cả 3 quận theo dõi, và 1 list riêng cho `"Khác"` sau chuyến cuối).
* **Kiểm chứng bằng `id(...)`:** `id(groups["Ba Đình"]) == id(groups["Cầu Giấy"]) == id(groups["Hai Bà Trưng"])` đều bằng `id(L)`, khác với `id(groups["Khác"])`.

## 2. Vì sao các quận dùng chung list

`dict.fromkeys(districts, [])` chỉ đánh giá biểu thức giá trị mặc định `[]` **một lần** và gán **cùng một tham chiếu** tới đối tượng list đó cho mọi khóa. Khi gọi `.append(code)` trên một quận, nội dung của chính đối tượng list đó bị thay đổi nên mọi quận trỏ tới nó đều thấy thay đổi.

Khởi tạo lại để mỗi quận có list riêng:

```python
groups = {district: [] for district in districts}
```

## 3. Lỗi của khóa "Khác"

Dòng gây lỗi là nhánh `else`:

```python
else:
    groups["Khác"] = [code]
```

Câu lệnh này **gán đè** khóa `"Khác"` bằng một list mới chỉ chứa `[code]` ở mỗi chuyến ngoài danh sách, làm mất các chuyến trước đó.

* **Sửa bằng `if` kiểm tra khóa (hoặc gom vào biến tạm `other` rồi gán cuối):**

  ```python
  other = []
  for code, district in trips:
      if district in groups:
          groups[district].append(code)
      else:
          other.append(code)
  if other:
      groups["Khác"] = other
  ```
* **Sửa bằng `setdefault`:** chỉ dùng được nếu cho phép tạo `"Khác"` ngay cả khi rỗng; với đặc tả *"chỉ có khi có ít nhất một chuyến"*, gom vào `other` rồi mới gán `groups["Khác"] = other` (hoặc kiểm tra `if "Khác" in groups`) đúng yêu cầu hơn.
* **So sánh độ phức tạp:** Hai cách có **cùng độ phức tạp thời gian $O(1)$ trung bình** cho mỗi chuyến (tra cứu/cập nhật hash map và `append` cuối list).

## 4. max(groups, key=len) so sánh gì

`max(groups, key=len)` duyệt qua các **khóa** (tên quận dạng `str`) và so sánh theo `len(district)` (độ dài chuỗi tên quận), **không phải** `len(groups[district])` (số chuyến).

* Với kịch bản, `"Hai Bà Trưng"` có độ dài chuỗi lớn nhất (12 ký tự, dài hơn `"Cầu Giấy"` và `"Ba Đình"`), nên bị chọn dù danh sách chuyến rỗng.

Viết lại `busiest` bằng một vòng lặp:

```python
def busiest(groups):
    if not groups:
        return None
    best_district = None
    best_count = -1
    for district, codes in groups.items():
        count = len(codes)
        if count > best_count:
            best_count = count
            best_district = district
    return best_district
```

## 5. Quy tắc khi bằng nhau

* Nếu đổi `>` thành `>=`, khi hai quận có cùng số chuyến lớn nhất, hàm sẽ chọn **quận đứng sau** (ghi đè `best_district`).
* Đặc tả cần quy tắc rõ ràng để tính xác định, tránh điều xe ngẫu nhiên hoặc lệch ưu tiên giữa các ca trực khi lượng đặt xe ngang nhau.

## 6. Độ phức tạp

* **Thời gian:** $O(n + k)$ (với $n$ là số chuyến, $k$ là số quận theo dõi): khởi tạo dict tốn $O(k)$, duyệt $n$ chuyến mỗi chuyến tra cứu/append tốn trung bình $O(1)$.
* **Không gian:** $O(n + k)$ để lưu các khóa và toàn bộ mã chuyến.
* **Kiểm tra `district in groups`:** tốn trung bình **$O(1)$** vì `dict` dùng bảng băm.
* **Vì sao không dùng `district in districts`:** `districts` là `list`, kiểm tra thành viên tốn **$O(k)$** mỗi chuyến (tổng chi phí kiểm tra lên tới $O(n \cdot k)$).

## 7. Thứ tự khóa

Từ Python 3.7+, `dict` bảo toàn thứ tự chèn. Các khóa theo dõi giữ đúng thứ tự của `districts`, và `"Khác"` luôn đứng cuối mà không cần sắp xếp vì chỉ được thêm vào `groups` **sau khi** vòng lặp duyệt hết `trips` (nếu có ít nhất một chuyến ngoài danh sách).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| --- | --- | --- |
| Không có chuyến (`trips=[]`, `districts=["Ba Đình"]`) | `{"Ba Đình": []}`, `busiest` -> `"Ba Đình"` | Khớp |
| Mọi chuyến đều ở quận ngoài danh sách | Các quận theo dõi có `[]`, `"Khác"` chứa đủ chuyến ở cuối | Khớp |
| Danh sách quận rỗng (`districts=[]`, `trips=[]`) | `{}`, `busiest` -> `None` | Khớp |
| Hai quận bằng số chuyến | `busiest` trả về quận đứng trước trong `groups` | Khớp |
| Quận tên dài nhất nhưng ít chuyến nhất | `busiest` chọn theo số chuyến, không theo độ dài tên | Khớp |