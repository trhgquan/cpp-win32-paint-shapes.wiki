Sửa đổi các đối tượng đang xuất hiện trên màn hình. Nói chung là sửa đổi một vài
sai lầm mà bạn vô tình tạo ra.

*Ai cũng có lúc mắc sai lầm. Mình mắc sai lầm và phải trả giá bằng 795k tiền học
lại 3 chỉ Đại số Tuyến tính.*

# 0. Giới thiệu toolbar, menu & shortcut

## Toolbar
Các nút trên toolbar giúp bạn làm lại cuộc đời:

![Capture.PNG](https://2.pik.vn/2021ddf68034-3feb-419b-a813-4ed5d4491b53.png)

## Menu

Các option này nằm trong menu Chỉnh sửa:

![Capture.PNG](https://2.pik.vn/20210fb20b47-3e77-45e4-a935-7f2db54596b5.png)

## Shortcut
* <kbd>DELETE</kbd> - Xóa (Remove)
* <kbd>Ctrl</kbd> + <kbd>X</kbd> - Cắt (Cut)
* <kbd>Ctrl</kbd> + <kbd>C</kbd> - Chép (Copy)
* <kbd>Ctrl</kbd> + <kbd>V</kbd> - Dán (Paste)

# 1. Chọn một hình
Cách chọn một hình trong Paint rất dễ. Làm thuần thục bước này là mấy bước sau
bạn dễ thở hơn á!
1. Chọn công cụ `Selection` trên toolbar.

2. Kéo thả một vùng. Hình được chọn là hình đầu tiên **nằm trọn vẹn bên trong vùng đó***.

*Gif demo mình để chung với section di chuyển!*

**Fact:** Bạn có thể chọn 7749 hình bằng cách vẽ một hình chữ nhật bao quanh mỗi
hình, nhưng không thể vẽ một hình chữ nhật nào để chọn người yêu cả.

# 2. Di chuyển hình
## Chọn cho đúng hình!
Trước hết, cái gì quan trọng phải nói 3 lần:
```C
for (int i = 0; i < 3; ++i) {
  printf("Chọn cho đúng hình, sai là còn cái nịt!\n");
}

// Fact: code này chạy được trên Linux!
```

Q: Chuyện gì xảy ra nếu mình **không** chọn một hình nào và thực hiện di chuyển?

A: Mặc định hình được chọn để di chuyển là hình **cuối cùng** bạn vẽ. Cho nên, bạn
không chọn hình gì hết mà lớ ngớ bấm di chuyển thì **hình được vẽ cuối cùng sẽ di chuyển**.

Q: Còn lỡ mình **không** vẽ một hình nào mà bấm di chuyển như thật?

A: Thì có cái nịt nó thèm di chuyển!

![chu-tien.jpg](https://2.pik.vn/2021d9e8194b-20dc-4f79-8596-bd62bc6bcab4.jpg)

## Chọn đúng hình rồi, sao nữa?
Thì làm Aladin và 40 tên cướp di chuyển vạn vật đi còn chờ gì nữa?

1. Chọn nút Move

2. Kéo thả hình vào chỗ thích hợp

![](https://media.giphy.com/media/sDj8V4ABLutf9q719D/giphy-downsized-large.gif)

[Hình gốc xem ở đây cho to và rõ](https://media.giphy.com/media/sDj8V4ABLutf9q719D/source.gif)

# 3. Xóa hình.

Đòi hỏi bạn phải làm thuần thục luxury pro vip các phần 1 và 2. Nôm na là giống 
di chuyển hình, nhưng bấm phát mất luôn:

![](https://media.giphy.com/media/PpLnsupFgOQoUXQjFm/giphy-downsized-large.gif)

[Hình gốc xem ở đây cho to và rõ](https://media.giphy.com/media/PpLnsupFgOQoUXQjFm/source.gif)

# 4. Cắt (Cut), Chép (Copy) và Dán (Paste)

Y như xóa hình, nhưng có vài cái khác:
- Với Cut, ta phù phép cho cái hình biến mất khỏi màn hình, sau đó nhấn Paste sẽ
khiến nó hiện trở lại! (giống [bùa Evanesco](https://vi.wikipedia.org/wiki/Danh_s%C3%A1ch_c%C3%A2u_th%E1%BA%A7n_ch%C3%BA_trong_Harry_Potter#Evanesce_(B%C3%B9a_bi%E1%BA%BFn_m%E1%BA%A5t)) trong Harry Potter ấy).
- Với Copy, ta phù phép nhân bản cái hình thành nhiều hình, cứ nhấn Paste là có
một hình mới xuất hiện! (giống [Geminio Curse aka *Lời nguyền Nhân bản*](https://vi.wikipedia.org/wiki/Danh_s%C3%A1ch_c%C3%A2u_th%E1%BA%A7n_ch%C3%BA_trong_Harry_Potter#Geminio_(L%E1%BB%9Di_nguy%E1%BB%81n_nh%C3%A2n_b%E1%BA%A3n)) trong Harry Potter ấy).

Và cái gì quan trọng phải nhắc đi nhắc lại nhiều lần: **NHỚ CHỌN ĐÚNG HÌNH!**

![](https://media.giphy.com/media/ijnYL5NfCAWwmDL0hT/giphy-downsized-large.gif)

[Hình gốc xem ở đây cho to và rõ](https://media.giphy.com/media/ijnYL5NfCAWwmDL0hT/source.gif)

# 5. Ý tưởng
Q: Tư duy kiểu gì mà chỉ chọn đúng 1 hình duy nhất thôi?

A: Đảm bảo user chắc chắn với lựa chọn của mình, cùng lắm thì chỉ xóa 1 shape thôi
không ảnh hưởng nhiều.

*Xạo đấy. Xử lý việc xóa nhiều shape cùng một lúc nó cực hơn nhiều, về ý tưởng là phải 
chọn những shape nằm trong vùng selection, sau đó xóa khỏi vector hình ban đầu. Nếu mình 
có cấu trúc dữ liệu hợp lý hơn + thuật toán ổn hơn thì sẽ cân nhắc, còn đây là làm naive 
duyệt mảng O(n) nên không mạo hiểm.*