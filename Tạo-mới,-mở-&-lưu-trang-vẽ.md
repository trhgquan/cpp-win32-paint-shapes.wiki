Cách lưu lại những gì đã làm, nhớ lại những gì đã lưu và quên hết những gì lầm lỡ.

# 0. Giới thiệu toolbar, menu & shortcut

## Toolbar

![Capture.PNG](https://2.pik.vn/2021d09cb9f0-ffad-479a-b56f-ff1ab7bd3f58.png)

## Menu

![Capture.PNG](https://2.pik.vn/2021bf0bbe0a-d81c-40fe-a38d-b88b137f1d70.png)

## Shortcut

* <kbd>Ctrl</kbd> + <kbd>N</kbd> - Tạo trang vẽ mới
* <kbd>Ctrl</kbd> + <kbd>O</kbd> - Mở trang vẽ đã lưu
* <kbd>Ctrl</kbd> + <kbd>S</kbd> - Lưu trang vẽ

# 1. Tạo mới trang vẽ

Để tạo mới trang vẽ, nhấn nút Tạo mới trang vẽ trên toolbar. 

Đặt vấn đề: giả sử bạn đã thao tác từ trước và lỡ tay nhấn nút này,
thế là sẽ reset hết! Vậy nên, mình đã đi tắt đón đầu xu thế, 
thêm vào một confirm box nho nhỏ để xác nhận xem bạn có muốn save
trước khi reset không.

Nhấn No để reset mà không nuối tiếc, Yes để mở menu lưu lại trang vẽ,
và Cancel để cảm thấy hối hận mà quay lại vẽ vời tiếp nhé!

![](https://media.giphy.com/media/08TD5vntSvD8Sn7Hmn/giphy.gif)

[Hình gốc xem ở đây cho to và rõ](https://media.giphy.com/media/08TD5vntSvD8Sn7Hmn/source.gif)

# 2. Lưu trang vẽ.

Để lưu trang vẽ, nhấn nút Lưu trang vẽ. Hộp thoại Save as sẽ
hiện ra, cho phép bạn chọn đường dẫn và tên file để lưu.

Nhấn Save để lưu lại nhé!

![](https://media.giphy.com/media/2Oacjqbh7XWJyd6wyM/giphy.gif)

[Hình gốc xem ở đây cho to và rõ](https://media.giphy.com/media/2Oacjqbh7XWJyd6wyM/source.gif)

# 3. Mở trang vẽ đã lưu.

Để mở trang vẽ, nhấn Mở trang vẽ. Chọn file trang vẽ đã lưu,
sau đó mở lên.

Lưu ý là file trang vẽ có định dạng text `.txt`, nên bạn cũng có thể
edit được. Cẩn thận edit xong không mở lên được!

![](https://media.giphy.com/media/fFrpWNMKGNVveSB3z6/giphy.gif)

[Hình gốc xem ở đây cho to và rõ](https://media.giphy.com/media/fFrpWNMKGNVveSB3z6/source.gif)

# Ý tưởng
- Nếu bạn chú ý thì các file trang vẽ có đuôi `.txt` và có nội dung khá dễ nhìn. 
  Mục đích chính là để parse cho dễ, hàm parse sử dụng `Source/Library/Tokeniser.h`; `Shape.parse()` được cài trong tất cả các shape. 
Tương tự với hàm `Shape.toString()` convert một shape sang `std::string` để ghi vào file.
- __Còn tại sao mình xài `std::string`, là vì mình thấy
  chuyển sang binary nó tốn nhiều nước mắt và trầm cảm quá!__ (nhưng bạn có thể tự chuyển
  sang binary, nhỉ?)