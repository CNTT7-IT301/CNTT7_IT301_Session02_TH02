# Phân tích và thiết kế kho sách Fahasa

## 1. Dữ liệu vào và kết quả

| Chức năng | Dữ liệu nhập | Kết quả và trường hợp đặc biệt |
|---|---|---|
| Xem kho | Không cần nhập thêm | In số thứ tự, mã, tên, tồn, giá của từng đầu sách rồi in tổng số đầu sách, số cuốn và giá trị tồn. Kho mẫu có 5 đầu sách, 74 cuốn, trị giá 6.867.000đ. Kho rỗng in “Kho sách đang trống.” |
| Nhập sách | Mã dạng chuỗi. Mã cũ cần số lượng. Mã mới cần tên, giá và số lượng. | Mã cũ cộng dồn và in tồn mới. Mã mới thêm vào cuối kho và in số đầu sách. Mã được bỏ khoảng trắng hai đầu và đổi sang chữ hoa. |
| Bán sách | Mã và số cuốn muốn bán | Trừ số cuốn bán và in tên sách cùng tồn còn lại. Bán hết thì số tồn bằng 0 và đầu sách vẫn nằm trong kho. |
| Top 3 | Không cần nhập thêm | In tối đa ba đầu sách theo tồn giảm dần. Nếu bằng nhau thì sách đứng trước trong kho xuất hiện trước. Kho rỗng in “Kho sách đang trống.” |
| Menu | Lựa chọn dạng chuỗi từ 1 đến 5 | Chọn 5 in “Đã đóng sổ kho. Hẹn gặp lại!” rồi kết thúc. Lựa chọn sai in “Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.” rồi hỏi lại. |

Các lỗi nghiệp vụ được in với tiền tố `Lỗi: `. Khi có lỗi, số tồn và danh sách đầu sách giữ nguyên.

| Tình huống | Nội dung sau tiền tố |
|---|---|
| Mã mới rỗng | Mã sách không được để trống |
| Gọi trực tiếp hàm thêm đầu sách mới với mã trùng | Mã sách <MÃ> đã có trong kho |
| Tên mới rỗng hoặc chỉ có dấu cách | Tên sách không được để trống |
| Giá rỗng, chữ, số thực, số âm hoặc 0 | Giá bán phải là số nguyên dương |
| Số lượng nhập hoặc bán mắc một trong các lỗi trên | Số lượng phải là số nguyên dương |
| Bán mã không tồn tại | Mã sách <MÃ> không có trong kho |
| Số bán lớn hơn tồn | Không đủ sách: còn <n> cuốn |

## 2. Luồng chương trình

1. Tạo bản sao kho mẫu một lần khi mở chương trình.
2. In menu và đọc lựa chọn. Chọn 5 thì kết thúc, chọn sai thì hỏi lại.
3. Chọn 1 hoặc 4 thì đọc dữ liệu kho để hiển thị. Với chức năng 1, cộng giá trị của từng dòng bằng số cuốn tồn nhân giá của dòng đó.
4. Chọn 2 thì tra mã để quyết định nhập thêm hay tạo đầu sách. Chọn 3 thì tra mã, kiểm tra số bán và số tồn.
5. Chỉ cập nhật kho sau khi dữ liệu hợp lệ. In kết quả hoặc thông báo lỗi rồi quay lại bước 2 với kho hiện tại.

## 3. Top 3 và thứ tự kho

Sắp xếp trực tiếp danh sách kho sẽ làm lần xem kho tiếp theo hiển thị theo số tồn thay vì thứ tự nhập. Hàm dùng `sorted` để tạo danh sách mới, sắp theo số tồn giảm dần rồi lấy ba dòng đầu. Phép sắp xếp ổn định nên FB002 và FB004 cùng tồn 25 cuốn vẫn xuất hiện theo thứ tự ban đầu. Danh sách mới chứa tham chiếu đến n đầu sách, chiếm O(n) bộ nhớ phụ.

## 4. Thời gian trong trường hợp xấu nhất

Gọi n là số đầu sách và coi độ dài các trường của mỗi sách là hữu hạn cố định.

| Chức năng | Big-O | Lý do |
|---|---|---|
| Xem kho | O(n) | In n dòng và duyệt kho để tính các tổng. |
| Nhập sách | O(n) | Tra mã có thể phải duyệt hết kho. Khi thêm đầu sách mới, bước kiểm tra trùng vẫn chỉ thêm một lượt duyệt. |
| Bán sách | O(n) | Tra mã tuyến tính rồi kiểm tra và cập nhật một đầu sách. |
| Top 3 | O(n log n) | Sắp xếp toàn bộ bản sao rồi lấy tối đa ba phần tử. |
