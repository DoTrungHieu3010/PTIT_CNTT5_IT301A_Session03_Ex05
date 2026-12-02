# Phân tích và thiết kế: nhật ký quẹt thẻ Viettel Tower

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1 | Số lượt k | In k lượt gần nhất, mới nhất trước | k sai: Lỗi: Số lượt phải là số nguyên dương |
| 2 | Mã thẻ, giờ HH:MM | Ghi vào cuối và in Đã ghi lượt kèm giờ và tổng số lượt | Giữ nguyên nhật ký và báo lỗi: sai mã thẻ, sai định dạng giờ, hoặc giờ sớm hơn lượt trước |
| 3 | Cách tra cứu; cách 1 thêm mã thẻ | Cách 1 in số lượt của thẻ; cách 2 in giờ đông nhất và số lượt | Sai mã thẻ báo lỗi định dạng; chọn sai: Lựa chọn không hợp lệ |
| 4 | Không nhập | Bảng thời gian và tỉ lệ tăng với n = 20000, 40000, 80000 | Không có |
| Menu chính, menu phụ | Lựa chọn chức năng | Chạy chức năng 1 đến 4; chọn 5 in Đã lưu nhật ký. Tạm biệt và thoát | Menu chính sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. Menu phụ sai: Lựa chọn không hợp lệ |

## 2. Luồng chương trình

1.Tạo nhật ký mẫu gồm 8 lượt quẹt đã xếp theo thời gian
2.Lặp lại việc in menu chính và đọc lựa chọn từ 1 đến 5
3.Chọn 1: nhập k nguyên dương rồi in k lượt gần nhất theo thứ tự mới trước cũ sau
4.Chọn 2: nhập mã thẻ và giờ HH:MM, kiểm tra hợp lệ và không lùi giờ rồi ghi vào cuối nhật ký
5.Chọn 3: hiện menu phụ để đếm số lượt của một thẻ hoặc tìm giờ đông nhất
6.Chọn 4: chạy benchmark bằng timeit trên 3 cỡ dữ liệu rồi in bảng so sánh
7.Chọn 5: in lời chào và thoát. Chọn sai menu thì báo lỗi rồi hỏi lại

## 3. Big-O

| Thao tác | Thời gian | Bộ nhớ phụ | Lý do |
| --- | --- | --- | --- |
| Xem k lượt gần nhất | O(k) | O(k) | Cắt và đảo ngược tối đa k phần tử cuối (với k nhỏ hơn hoặc bằng n) |
| Ghi lượt quẹt mới | O(1) | O(1) | Chỉ kiểm tra lượt cuối và thêm vào cuối list bằng append |
| Đếm lượt một thẻ | O(n) | O(1) | Duyệt qua toàn bộ n lượt, chỉ dùng 1 biến đếm |
| Tìm giờ đông nhất | O(n) | O(1) | Duyệt qua n lượt và cộng vào mảng cố định 24 phần tử |

## 4. Số đo trên máy của bạn

| n | Đếm lượt một thẻ | Giờ đông nhất |
| --- | --- | --- |
| 20.000 | 0.58 | 1.47 |
| 40.000 | 1.35 (x2.3) | 2.30 (x1.6) |
| 80.000 | 3.98 (x3.0) | 6.03 (x2.6) |

Nhận xét:
-Khi n tăng gấp đôi, thời gian chạy tăng khoảng quanh mức 2 lần (có dao động nhẹ), phù hợp với độ phức tạp tuyến tính O(n)
-Không kết luận từ một lần chạy vì kết quả bị ảnh hưởng bởi các tiến trình chạy nền, tốc độ CPU thay đổi và bộ nhớ đệm; cần lặp nhiều lần bằng timeit để lấy trung bình ổn định hơn
