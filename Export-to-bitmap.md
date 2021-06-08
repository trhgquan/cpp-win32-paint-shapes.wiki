Trang này hướng dẫn cách export file hình ra bitmap.

# Cách làm
1. Vào `File > Xuất ra file bitmap.`
2. Chọn chỗ lưu, tên file.
3. Nhấn Save là xong.

(gif demo export bitmap)

# Ý tưởng
- Mình dùng [BitBlt để chuyển màn hình sang struct `HBITMAP`](https://stackoverflow.com/questions/9524393/how-to-capture-part-of-the-screen-and-save-it-to-a-bmp).
- Tài liệu tham khảo về cách tạo bitmap header và tạo file bitmap từ struct `HBITMAP`: 
  [Microsoft Win32 docs](https://docs.microsoft.com/vi-vn/windows/win32/gdi/storing-an-image?redirectedfrom=MSDN)