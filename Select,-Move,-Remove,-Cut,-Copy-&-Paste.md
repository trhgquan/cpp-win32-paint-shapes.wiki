Sửa đổi các đối tượng đang xuất hiện trên màn hình. Nói chung là sửa đổi một vài
sai lầm mà bạn vô tình tạo ra.

*Ai cũng có lúc mắc sai lầm. Mình mắc sai lầm và phải trả giá bằng 795k tiền học
lại 3 chỉ Đại số Tuyến tính.*

# 0. Giới thiệu toolbar, menu & shortcut

## Toolbar
Các nút trên toolbar giúp bạn làm lại cuộc đời:

(hình toolbar)

Các nút được đánh số lần lượt:
1. Vẽ một vùng chọn (Selection) hình chữ nhật, chọn hình đầu tiên nằm trọn vẹn bên trong vùng đó
2. Di chuyển (Move) hình được chọn
3. Xóa (Remove) hình được chọn
4. Copy (Copy) hình được chọn
5. Cắt (Cut) hình được chọn
6. Dán (Paste) hình được chọn

## Menu

Các option này nằm trong menu Chỉnh sửa:

(hình menu chỉnh sửa)

## Shortcut
* <kbd>DELETE</kbd> - Xóa (Remove)
* <kbd>Ctrl</kbd> + <kbd>X</kbd> - Cắt (Cut)
* <kbd>Ctrl</kbd> + <kbd>C</kbd> - Chép (Copy)
* <kbd>Ctrl</kbd> + <kbd>V</kbd> - Dán (Paste)

# 1. Chọn một hình
Cách chọn một hình trong Paint rất dễ. Làm thuần thục bước này là mấy bước sau
bạn dễ thở hơn á!
1. Chọn công cụ `Selection` trên toolbar.

2. Kéo thả một vùng. Hình được chọn là hình đầu tiên nằm trọn vẹn trong vùng đó.

(gif mô tả kéo thả)

**Tips:** Bạn có thể chọn 7749 hình bằng cách vẽ một hình chữ nhật bao quanh mỗi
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

(gif di chuyển hình)

# 3. Xóa hình.

Đòi hỏi bạn phải làm thuần thục luxury pro vip các phần 1 và 2. Nôm na là giống 
di chuyển hình, nhưng bấm phát mất luôn:

(gif xóa hình)

# 4. Cắt (Cut), Chép (Copy) và Dán (Paste)

Y như xóa hình, nhưng có vài cái khác:
- Với Cut, ta phù phép cho cái hình biến mất khỏi màn hình, sau đó nhấn Paste sẽ
khiến nó hiện trở lại! (giống [bùa Evanesco](https://vi.wikipedia.org/wiki/Danh_s%C3%A1ch_c%C3%A2u_th%E1%BA%A7n_ch%C3%BA_trong_Harry_Potter#Evanesce_(B%C3%B9a_bi%E1%BA%BFn_m%E1%BA%A5t)) trong Harry Potter ấy).
- Với Copy, ta phù phép nhân bản cái hình thành nhiều hình, cứ nhấn Paste là có
một hình mới xuất hiện! (giống [Geminio Curse aka *Lời nguyền Nhân bản*](https://vi.wikipedia.org/wiki/Danh_s%C3%A1ch_c%C3%A2u_th%E1%BA%A7n_ch%C3%BA_trong_Harry_Potter#Geminio_(L%E1%BB%9Di_nguy%E1%BB%81n_nh%C3%A2n_b%E1%BA%A3n)) trong Harry Potter ấy).

Và cái gì quan trọng phải nhắc đi nhắc lại nhiều lần: **NHỚ CHỌN ĐÚNG HÌNH!**

(gif demo cut, copy, paste)

# 5. Ý tưởng