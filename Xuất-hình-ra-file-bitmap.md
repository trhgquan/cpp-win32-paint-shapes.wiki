Trang này hướng dẫn cách export file hình ra bitmap.

# Cách làm
1. Vào `File > Xuất ra file bitmap.`
2. Chọn chỗ lưu, tên file.
3. Nhấn Save là xong.

![](https://media.giphy.com/media/CJI69tr0DQijVJbNnt/giphy.gif)

[Hình gốc xem ở đây cho to và rõ](https://media.giphy.com/media/CJI69tr0DQijVJbNnt/source.gif)

Tác phẩm bên trên sau khi export ra bitmap:

![doremon.bmp](https://2.pik.vn/20215cc0f746-cb6c-4a88-8308-ab4d33169df3.png)

**Có đuôi .png vì host tự convert lại PNG á!**

# Ý tưởng
- Mình dùng [BitBlt để chuyển màn hình sang struct `HBITMAP`](https://stackoverflow.com/questions/9524393/how-to-capture-part-of-the-screen-and-save-it-to-a-bmp).
- Tài liệu tham khảo về cách tạo bitmap header và tạo file bitmap từ struct `HBITMAP`: 
  [Microsoft Win32 docs](https://docs.microsoft.com/vi-vn/windows/win32/gdi/storing-an-image?redirectedfrom=MSDN)