Cách lưu lại những gì đã làm, nhớ lại những gì đã lưu và quên hết những gì lầm lỡ.

# 0. Giới thiệu toolbar & menu

(hình toolbar)

Các nút trên toolbar được đánh số lần lượt:
1. Tạo mới trang vẽ (New workspace)
2. Mở trang vẽ (Load workspace)
3. Lưu trang vẽ (Save workspace)

Ngoài ra, bạn có thể thao tác qua menu:

(hình menu)

# 1. Tạo mới trang vẽ

Để tạo mới trang vẽ, nhấn New workspace. 

Đặt vấn đề: giả sử bạn đã thao tác từ trước và lỡ tay nhấn nút này,
thế là sẽ reset hết! Vậy nên, mình đã đi tắt đón đầu xu thế, 
thêm vào một confirm box nho nhỏđể xác nhận xem bạn có **thực sự** muốn reset không.

Nhấn Yes để reset mà không nuối tiếc, No để mở menu lưu lại trang vẽ,
và Cancel để tiếp tục thao tác nhé!

(gif new workspace)

# 2. Lưu trang vẽ.

Để lưu trang vẽ, nhấn Save workspace. Hộp thoại Save as sẽ
hiện ra, cho phép bạn chọn đường dẫn và tên file để lưu.

Nhấn Save để lưu lại nhé!

(gif save workspace)

# 3. Mở trang vẽ đã lưu.

Để mở trang vẽ, nhấn Load workspace. Chọn file workspace đã lưu,
sau đó mở lên.

Lưu ý là nếu file workspace có dạng `.txt`, nên bạn cũng có thể
edit được. Cẩn thận edit xong không mở lên được!

# Ý tưởng
- Nếu bạn chú ý thì các file workspace có đuôi `.txt` và có nội dung khá dễ nhìn. 
  Mục đích chính là để parse cho dễ, hàm parse sử dụng `Source/Library/Tokeniser.h`; `Shape.parse()` được cài trong tất cả các shape. Tương tự với hàm `Shape.toString()` convert một shape sang `std::string` để ghi vào file.
- __Còn tại sao mình xài `std::string`, là vì mình thấy
  chuyển sang binary nó tốn nhiều nước mắt và trầm cảm quá!__ (nhưng bạn có thể tự chuyển
  sang binary, nhỉ?)