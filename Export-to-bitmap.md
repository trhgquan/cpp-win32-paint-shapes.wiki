Trang này hướng dẫn cách export file hình ra bitmap.

# Cách làm
1. Vào `File > Export to bitmap`
2. Chọn chỗ lưu, tên file.
3. Nhấn Save là xong.

(gif demo export bitmap)

# Ý tưởng
- Mình dùng [PrintWindow](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-printwindow) để capture client area, sau đó tạo file từ struct `HBITMAP` vừa capture.
- Tài liệu tham khảo về cách tạo bitmap header và tạo file bitmap từ struct `HBITMAP`: 
  [Microsoft Win32 docs](https://docs.microsoft.com/vi-vn/windows/win32/gdi/storing-an-image?redirectedfrom=MSDN)