# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu)             | Kết quả in ra khi hợp lệ    | Thông báo trong các bẫy         |
|-----------|---------------------------------|-----------------------------|---------------------------------|
| 1         |Không nhập                       |Mỗi đơn một dòng có số thứ tự|Danh sách rỗng                   |
| 2         |Mã, người nhận, quận, tiền thu hộ|Đã thêm đơn                  |Thông báo lỗi mã trống, trùng,...|
| 3         |Mã đơn                           |Tìm thấy: <đơn>              |Không tìm thấy đơn               |
| 4         |Tên quận                         |Quận <tên> có <k> đơn        |Lỗi: Quận không được trống       |
| Menu      |lựa chọn                         |Chạy chức năng từ 1-5        |Lựa chọn không hợp lệ            |

## 2. Luồng chương trình
orders = bản sao đơn mẫu
lặp mãi:
    in menu, đọc lựa chọn (bỏ khoảng trắng hai đầu)
    nếu "1": in danh sách + tổng
    nếu "2": đọc 4 trường; thử add_order; nếu ValueError thì in "Lỗi: ..."
    nếu "3": đọc mã; find_order; in kết quả + số lần so sánh
    nếu "4": đọc quận; in số đơn
    nếu "5": in lời tạm biệt, thoát vòng lặp
    ngược lại: in "Lựa chọn không hợp lệ..." rồi quay lại đầu vòng lặp
## 3. Số lần so sánh của tra cứu

| Trường hợp  | 5 đơn mẫu | n đơn |
|-------------|-----------|-------|
| Mã ở đầu    |1 (GH1001) |1      |
| Mã ở cuối   |5 (GH1005) |n      |
| Mã không có |5          |n      |

## 4. Big-O

| Chức năng              | Big-O thời gian | Lý do                                      |
|------------------------|-----------------|--------------------------------------------|
|1. Xem danh sách + tổng |O(n)             |In và cộng từng đơn, mỗi đơn một lần        |
|2. Thêm đơn             |O(n)             |Phải duyệt cả danh sách để kiểm tra trùng mã|
|3. Tra cứu              |O(n)             |Xấu nhất duyệt hết n đơn                    |
|4. Đếm theo quận        |O(n)             |Phải xét mọi đơn, không dừng sớm được       |