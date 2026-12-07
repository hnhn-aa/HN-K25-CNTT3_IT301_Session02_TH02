Phân tích và thiết kế: kho sách Fahasa

Input / Output
Chức năng	Dữ liệu nhập (kiểu)	Kết quả in ra khi hợp lệ	Thông báo trong các bẫy
1			Chức năng (Number)  Trả về danh sách các đầu    Kho sách đang trống.
                                                            sách có số thứ tự và dòng
                                                            tổng đầu sách, tổng số cuốn,
                                                            tổng giá trị tồn
2			Chức năng (Number), Mã đã có: in tên, số tồn    Mã sách không được để trống,
            Mã sách (String),   và tồn mới sau cộng dồn.    mã sách đã có trong kho,
            Tên sách (String),  Mã mới: Đã thêm sách mới    tên sách không được để trống,
            Giá bán (Number),   <mã>. Kho có  đầu sách   giá bán và số lượng phải là
            Số lượng (Number)                               số nguyên dương
3			Chức năng (Number), Đã bán. <tên> còn  cuốn  Mã sách không có trong kho,
            Mã sách (String),                               số lượng phải là số nguyên
            Số lượng (Number)                               dương, không đủ sách tồn
4			Chức năng (Number)  In Top 3 sách tồn nhiều     Kho sách đang trống.
                                nhất theo số thứ tự
Menu		Chức năng (Number)	Hiển thị thông tin theo     Lựa chọn không hợp lệ,
                                chức năng                   vui lòng nhập số từ 1 đến 5.

Luồng chương trình

+ Chức năng 1:
    - Bước 1: Nhập số chọn chức năng
    - Bước 2: Kiểm tra kho có rỗng hay không
    - Bước 3: Duyệt qua mảng bằng vòng lặp để in từng đầu sách có số thứ tự
    - Bước 4: Tính tổng số đầu sách, tổng số cuốn tồn, tổng giá trị tồn và in dòng tổng
+ Chức năng 2:
    - Bước 1: Nhập số chọn chức năng
    - Bước 2: Nhập mã sách và kiểm tra mã sách đã có trong kho hay chưa
    - Bước 3: Nếu mã đã có thì in tên sách, số tồn, nhập số lượng thêm và cộng dồn vào tồn kho
    - Bước 4: Nếu mã chưa có thì nhập tên sách, giá bán, số lượng, kiểm tra hợp lệ và thêm vào cuối mảng
    - Bước 5: Thông báo hoàn tất hoặc báo lỗi nếu dữ liệu sai
+ Chức năng 3:
    - Bước 1: Nhập số chọn chức năng
    - Bước 2: Nhập mã sách và số lượng cần bán
    - Bước 3: Kiểm tra mã sách tồn tại, số lượng hợp lệ và không vượt quá số tồn
    - Bước 4: Trừ tồn kho và hiển thị số cuốn còn lại hoặc thông báo lỗi
+ Chức năng 4:
    - Bước 1: Nhập số chọn chức năng
    - Bước 2: Kiểm tra kho có rỗng hay không
    - Bước 3: Sắp xếp bản sao danh sách giảm dần theo số tồn, giữ thứ tự kho khi bằng nhau và lấy 3 đầu sách đầu tiên
    - Bước 4: Hiển thị thông tin Top 3 theo định dạng
+ Chức năng 5:
    - Bước 1: Nhập số chọn chức năng
    - Bước 2: In thông báo đóng sổ kho và kết thúc chương trình

- Top 3 và thứ tự của kho; bộ nhớ phụ:
    Không được sắp xếp thẳng trên danh sách kho vì chức năng Top 3 chỉ để xem thống kê, nếu sắp xếp trực tiếp sẽ làm xáo trộn thứ tự nhập kho gốc khi xem lại danh sách ở chức năng 1 và làm sai quy tắc giữ thứ tự kho khi số tồn bằng nhau.

    Sử dụng hàm sorted tạo danh sách mới nên không làm đổi thứ tự của kho gốc và vẫn giữ đúng thứ tự khi tồn bằng nhau nhờ tính ổn định của thuật toán Timsort.

    Bộ nhớ phụ tốn thêm là O(n) theo số đầu sách n do cần tạo danh sách mới chứa n phần tử khi sắp xếp.

Big-O
Chức năng	    Big-O thời gian	    Lý do
1               O(n)                Mỗi lần hiển thị cần duyệt qua toàn bộ mảng để in
                                    và tính tổng số cuốn, tổng giá trị tồn
2               O(n)                Mỗi lần nhập cần duyệt mảng để kiểm tra mã sách đã
                                    có trong kho hay chưa, cộng dồn hoặc thêm cuối tốn O(1)
3               O(n)                Mỗi lần bán cần duyệt qua toàn bộ mảng để tìm mã sách
                                    cần bán, kiểm tra và trừ tồn tốn O(1)
4               O(n log n)          Mỗi lần xem Top 3 cần sắp xếp toàn bộ n đầu sách bằng
                                    hàm sorted tốn O(n log n), sau đó lấy 3 phần tử đầu tốn O(1)