PHÂN TÍCH LỖI - BÀI 1

Câu 1. Phân tích điều kiện vòng lặp
Với danh sách có 4 đơn, điều kiện i < len(orders) - 1 cho biến i chạy các giá trị 0, 1, 2.
Đơn ở vị trí 3 (DH1004) không được xét vì điều kiện vòng lặp không cho phép i đạt đến 3.

Câu 2. Bảng chạy tay khi tìm DH0903
| Lượt | i | checked | Đơn đang xét |
|---|---|---|---|
| 1 | 0 | 1 | DH0901 |
| 2 | 1 | 1 | DH0902 |
| 3 | 1 | 1 | DH0902 |
| 4 | 1 | 1 | DH0902 |
Từ lượt 2, giá trị i không còn thay đổi vì đơn DH0902 có trạng thái "Đã hủy". Chương trình gặp lệnh continue và bỏ qua lệnh i += 1.
Vòng lặp không bao giờ dừng vì i luôn bằng 1.

Câu 3. Lệnh gây lỗi
Lệnh continue làm vòng lặp bỏ qua lệnh i += 1.
Cần kiểm tra trạng thái và mã đơn bằng câu lệnh điều kiện, sau đó tăng i ở cuối mỗi lượt lặp.

Câu 4. Kiểm tra số đơn đã xét
Trong code hiện tại, đơn đã hủy không được cộng vào checked vì lệnh continue được thực hiện trước lệnh checked += 1.
Cần tăng checked trước khi kiểm tra trạng thái đơn để tính cả đơn đã hủy.

Câu 5. Tra mã DH0902
Kết quả đúng là (None, 3).
Vì DH0902 có trạng thái "Đã hủy" nên được coi như không tồn tại. Tuy nhiên, đơn này vẫn được tính vào số đơn đã xét. Không được trả về vị trí 1.

Câu 6. Trường hợp tốt nhất và xấu nhất
- Trường hợp tốt nhất: Xét 1 đơn khi mã cần tìm nằm ở vị trí đầu tiên và đơn chưa bị hủy.
- Trường hợp xấu nhất: Xét n đơn khi mã nằm ở cuối danh sách hoặc không tồn tại trong danh sách.

Câu 7. Ba bộ dữ liệu kiểm thử
**Trường hợp 1: Mã có**
Danh sách có 4 đơn, tìm mã DH1002 ở vị trí 1.
Kết quả mong đợi: (1, 2).

**Trường hợp 2: Mã không có**
Danh sách có 4 đơn, tìm mã DH9999 không tồn tại.
Kết quả mong đợi: (None, 4).

**Trường hợp 3: Danh sách rỗng**
Danh sách đơn hàng là [], tìm mã DH1001.
Kết quả mong đợi: (None, 0).