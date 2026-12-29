# Phân tích và thiết kế: cước taxi Vinasun

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bảng cước | Không nhập; dùng loại xe đang chọn | Bốn dòng bảng cước của xe 4 hoặc xe 7 | Không có bẫy dữ liệu |
| 2. Chọn loại xe | Chuỗi `4` hoặc `7`, bỏ khoảng trắng đầu/cuối | `Đang tính cho xe <4/7> chỗ` | `Lỗi: Loại xe phải là 4 hoặc 7` |
| 3. Tính một chuyến | Chuỗi quãng đường km | `<km> | bậc <b> | <cước>` | `Lỗi: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân` |
| 4. Tính nhiều chuyến | Chuỗi quãng đường cách nhau bởi dấu `;` | Mỗi chuyến theo dòng rồi `Tổng <n> chuyến: <cước>` | Chuyến sai: `Lỗi: Chuyến thứ <k>: <lỗi>`; không chuyến: `Lỗi: Chưa nhập chuyến nào` |
| 5. Thoát | Chọn `5` | `Tạm biệt!` | Không có |

Chọn menu ngoài `1-5` in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` Không dừng chương trình.

## 2. Luồng chương trình và menu phụ

1. Khởi tạo loại xe là `"4"`.
2. In menu chính và đọc lựa chọn.
3. `1`: in bảng cước của loại xe hiện tại.
4. `2`: đọc loại xe; kiểm tra `"4"`/`"7"`; hợp lệ thì cập nhật loại xe và in thông báo, sai thì in lỗi.
5. `3`: đọc quãng đường, đổi sang đơn vị 0,1 km, tra bậc và tính cước; bắt và in lỗi khi sai.
6. `4`: tách chuỗi bằng `;`, bỏ phần rỗng; nếu không còn phần nào thì báo chưa nhập; lần lượt đổi từng quãng đường, dừng và báo chuyến sai đầu tiên; nếu tất cả hợp lệ thì in từng chuyến và tổng.
7. `5`: in lời tạm biệt và kết thúc; lựa chọn khác thì in thông báo và quay lại menu.

## 3. bisect_left hay bisect_right: bảng bậc

`bisect_left` được chọn. Với `LIMITS = [10, 100, 300]`, kết quả tra bậc (0 đến 3) như sau:

| km | bisect_left | bậc left | bisect_right | bậc right |
|---|---:|---:|---:|---:|
| 1 | 0 | 1 | 1 | 2 |
| 1.1 | 1 | 2 | 1 | 2 |
| 10 | 1 | 2 | 2 | 3 |
| 10.1 | 1 | 2 | 2 | 3 |
| 30 | 2 | 3 | 3 | 4 |
| 30.1 | 2 | 3 | 3 | 4 |

`bisect_right` làm ngưỡng chính xác rơi sang bậc trên, trái ngược quy tắc “đến”; `bisect_left` giữ đúng ngưỡng ở bậc dưới.

## 4. Cước lũy tiến: giải thuật, chạy tay 12.5 km

Lưu quãng đường thành đơn vị 0,1 km, ví dụ 12.5 km = `125`.

1. Bậc 1 lấy phần quãng đường trong `[0, 10]`: `10/10 * 12.000 = 12.000đ`.
2. Bậc 2 lấy phần trong `(10, 100]`: `90/10 * 15.800 = 142.200đ`.
3. Bậc 3 lấy phần trong `(100, 125]`: `25/10 * 13.600 = 34.000đ`.
4. Tổng: `12.000 + 142.200 + 34.000 = 188.200đ`.

Dùng số nguyên theo 0,1 km tránh sai do biểu diễn nhị phân của số thực; phép nhân và chia nguyên cũng làm kết quả tiền theo quy tắc của đề.

## 5. Thêm bậc mới; Big-O

Khi thêm bậc:
- Thêm ngưỡng mới theo thứ tự tăng dần vào `LIMITS`.
- Thêm đơn giá tương ứng cho xe 4 chỗ và xe 7 chỗ vào `RATES`.
- Cập nhật bảng hiển thị trong `show_table`/tài liệu nếu cần.
- Không cần sửa chuỗi điều kiện vì `tier_of` dùng `bisect_left`.

Ngược lại, với chuỗi `if … elif`, mỗi thay đổi ngưỡng hoặc số bậc thường phải thêm/sửa điều kiện và kiểm tra thứ tự lại. Tra bậc bằng `bisect_left` có độ phức tạp `O(log n)` với `n` là số ngưỡng.
