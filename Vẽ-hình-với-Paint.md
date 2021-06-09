Page này sẽ giới thiệu chức năng vẽ của Paint, từ cơ bản đến vài thứ pro vip hơn tí.

# 0. Giới thiệu toolbar
Các nút trên toolbar hỗ trợ vẽ hình:

![Capture.PNG](https://2.pik.vn/2021d3ac1254-f937-4ffd-87dc-1bbd80634d44.png)

**Fun fact:** icon các nút trên được vẽ bằng MS Paint (và tất nhiên là tự vẽ!)

# 1. Vẽ hình cơ bản
Bước 1: Chọn shape trên taskbar. Mặc định bạn sẽ vẽ 1 đường thẳng (Line).

Bước 2: Kéo thả chuột để vẽ hình. Buông chuột ra là xong rồi ó!

![](https://media.giphy.com/media/Pk9schrtqvQXrS3dmK/giphy-downsized-large.gif)

[Hình gốc xem ở đây cho to và rõ](https://media.giphy.com/media/Pk9schrtqvQXrS3dmK/source.gif)

*Xin lỗi vì gif nhìn hơi sida, mình upload lên giphy rồi nhúng về nhưng GitHub làm giảm
chất lượng & kích thước* :(

# 2. Vẽ hình nâng cao
## Chọn màu vẽ.

![](https://media.giphy.com/media/rseNEghPwl8ccvEfsD/giphy-downsized-large.gif)

[Hình gốc xem ở đây cho to và rõ](https://media.giphy.com/media/rseNEghPwl8ccvEfsD/source.gif)

## Chọn nét vẽ.

![](https://media.giphy.com/media/NJ4AoeYP6EukT4dxoa/giphy-downsized-large.gif)

[Hình gốc xem ở đây cho to và rõ](https://media.giphy.com/media/NJ4AoeYP6EukT4dxoa/source.gif)

# 3. Ý tưởng
## Quá trình vẽ
- Mình lưu tất cả các shape đã vẽ vào 1 vector, sau khi thêm mới 1 shape
vào vector thì mình redraw lại toàn màn hình (dùng [BitBlt](https://docs.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-bitblt) cho đỡ giật và [InvalidateRect](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-invalidaterect) _(không clear background)_ để clear màn hình).
- Với hình tròn và hình vuông, bắt buộc 2 điểm `topLeft` và `rightBottom` phải nằm
trên đường chéo của hình vuông. Bài toán đặt ra là phải ánh xạ `topLeft` và `rightBottom` về
2 điểm nằm trên cùng 1 đường chéo, và mình nghĩ nó khá đơn giản nếu bạn đọc code của mình 
`(Source/Library/Geometric.h)`.

## Màu vẽ / nét vẽ
- Với mỗi shape, mình có một object `ShapeGraphic` lưu lại các thông số 
của shape (nét vẽ, màu vẽ, ..), cài luôn `ShapeGraphic::toString()` để có thể
in mấy cái thông số này ra dạng text. Mình đặt một global variable `ShapeGraphic`
luôn, mỗi lần vẽ 1 shape mới thì chỉ việc truyền global variable này vào constructor
là xong.
- Với mỗi lần đổi màu / nét, mình sẽ gán màu / nét mới vào global `ShapeGraphic` bên trên.
