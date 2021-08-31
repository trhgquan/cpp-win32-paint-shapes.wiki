<h2 style="text-align: left;">31/08/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Cập nhật LICENSE & workflow upload release artifact. Giờ có thể download bản x64 mà không cần clone về build cho mệt (tất nhiên bản x86 vẫn phải tự clone về build)</li>
</ul>
<p></p>
<h2 style="text-align: left;">29/06/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Thầy Quang dạy kỹ thuật vip pro: xài singleton với smart pointer; vậy nên áp dụng luôn
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">15/06/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Submit đồ án</li>
</ul>
<p></p>
<h2 style="text-align: left;">10/06/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Move hết phần xử lý hotkey vào HotkeyController</li>
  <li>
    Fix bug chức năng cut (không catch exception - mình bỏ try catch luôn vì 2
    procedure bên trên đã có try catch rồi).
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">09/06/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Đổi favicon</li>
  <li>Đổi cursor khi di chuyển hình</li>
  <li>Chỉnh sửa dialog About</li>
  <li>Thêm hotkey cho các chức năng</li>
  <li>Thêm exception cho các controller xử lý cut copy paste xóa.</li>
</ul>
<p></p>
<h2 style="text-align: left;">08/06/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Thêm menu Chỉnh sửa</li>
  <li>Fix con bug đổi vị trí topLeft rightBottom</li>
  <li>Chuyển hết flag về 1 biến duy nhất.</li>
  <li>Export ra bitmap bằng BitBlt, không xài PrintWindow nữa.</li>
  <ul>
    <li>(dùng PrintWindow nó chụp chung với toolbar &amp; statusbar)</li>
  </ul>
</ul>
<p></p>
<h2 style="text-align: left;">07/06/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Thêm statusbar</li>
</ul>
<p></p>
<h2 style="text-align: left;">06/06/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>
    Thêm chức năng cut, copy &amp; paste, hoạt động de-facto nhưng chưa vừa ý.
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">05/06/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Thêm chức năng select.</li>
  <li>Đã có thể move hình tùy ý (tất nhiên sau khi select hình đó).</li>
  <li>Thêm chức năng remove.</li>
  <li><b>Bắt đầu viết wiki hướng dẫn sử dụng.</b></li>
</ul>
<p></p>
<h2 style="text-align: left;">04/06/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>
    Thêm chức năng move, đến thời điểm hiện tại chỉ move được hình vẽ cuối cùng.
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">03/06/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>
    Sau rất nhiều nỗ lực, mình đã chữa thành công bệnh động kinh khi vẽ quá
    nhiều hình&nbsp;trên app.
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">02/06/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>
    Thêm attribute _backgroundBrush cho class ShapeGraphic, phòng khi cần vẽ
    shape có background transparent (NULL_BRUSH).
    <i
      >(cái shape có background transparent là selection rectangle - làm
      sau).</i
    >
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">01/06/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Thêm chức năng export hình ra file .bmp</li>
</ul>
<p></p>
<h2 style="text-align: left;">31/05/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>
    Bằng một cách tình cờ, mình đã tìm ra được cách chữa bệnh động kinh cho
    toolbar.
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">29 - 30/05/2021</h2>
<div>
  Đến thời điểm này các chức năng cơ bản tương đối hoàn tất. Các phần sau hầu
  hết là fix bug, thêm feature và thay đổi nhiều thứ.
</div>
<p></p>
<ul style="text-align: left;">
  <li>Viết menu &amp; xử lý chọn line style.</li>
  <li>Thêm các option với file (New, Open, Save) vào menu File.</li>
</ul>
<p></p>
<h2 style="text-align: left;">28/05/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>
    Viết dialog &amp; xử lý chọn mầu vẽ, giờ đã có thể set mầu cho line và
    background.
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">27/05/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>
    Fix con bug to đùng: operator[] không throw exception nên không bắt được
    hết. Phải xài std::vector::at().
  </li>
  <li>
    Fix thêm con bug trong confirmation box: nhấn cancel mà open dialog vẫn mở
    =&gt; do trả về flag nên phải compare với flag, không dùng bool nữa.
  </li>
  <li>
    Chỉnh lại kích thước temp file trong mấy cái dialog box, bình thường là 256
    * MAX_STRINGLOAD, giờ thành MAX_PATH + 1.
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">26/05/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Mấy cái button mở / save / mở file mới giờ đã hoạt động đúng logic.</li>
</ul>
<p></p>
<h2 style="text-align: left;">25/05/2021</h2>
<p></p>
<ul>
  <li>
    Tách controller thành các namespace riêng cho thỏa mãn thú tính (dễ type).
  </li>
  <li>
    Remove con bug chúa lúc load hình - do không check sự kiện isDrawing nên vẽ
    lại hình cuối.
  </li>
  <li>
    Thêm dialog mở file / save file, nhưng chưa modify cho các chức năng hoạt
    động đúng logic.
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">24/05/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>
    Fix được con bug chúa GDI Objects không bị clear lúc clear cả màn hình.
  </li>
  <ul>
    <li>Bí kíp: dùng RedrawWindow với flags thích hợp.</li>
  </ul>
  <li>Gom hết các graphic attribute của shape vào 1 class.</li>
</ul>
<p></p>
<h2 style="text-align: left;">23/05/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Xài được cursor hình Pepe the Frog &gt; đưa cursor vào resource.</li>
  <li>Thêm confirmation box trước khi clear content.</li>
  <li>Thêm các nút chọn hình (aka giờ có thể chọn hình để vẽ tùy ý)</li>
  <li>
    Chia code xử lý thành Controller và EventHandler, quy tắc là event ánh xạ
    đến EventHandler và EventHandler gọi Controller xử lý từng thứ một.
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">22/05/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>
    Fix con bug vẽ hình khá to (không xóa HPEN sau khi tạo $\rightarrow
    \mathcal{S}(n^2) \rightarrow$ GDI leak gây treo app khi vẽ được khoảng 20
    hình).
  </li>
  <ul>
    <li>Ngoài lề:&nbsp;</li>
    <ul>
      <li>
        cách detect: vào Task Manager &gt; Details &gt; Show column &gt; GDI
        objects. Thấy số lượng GDI objects tăng đột biến mặc dù chỉ vẽ 1 hình
        thì biết là có gì đó sai cmnl.
      </li>
      <li>
        cách fix: xóa các GDI objects không cần thiết sau mỗi lần vẽ xong. Cách
        xóa thì tùy object, nhưng Google có hết.
      </li>
    </ul>
  </ul>
  <li>
    Viết thêm ít thuật hình học (đúng nghĩa) đơn giản để reposition các điểm
    topLeft và rightBottom về đúng vị trí (trừ line).
  </li>
  <li>Viết test code đọc ghi, ổn ccmnl.</li>
</ul>
<p></p>
<h2 style="text-align: left;">21/05/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Viết factory method tạo shape.</li>
  <li>
    Shape được lưu vào vector ở đúng chỗ cần ở, vector đó cũng được vẽ lại lên
    screen sau khi user release mouse button.
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">20/05/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>Nghĩ ra vụ vẽ lại toàn bộ screen sau khi user release mouse button.</li>
  <li>Thêm các class quản lý shapes.</li>
  <li>
    Thêm mấy button cơ bản (new, open &amp; save) nhưng chưa viết handler.
  </li>
</ul>
<p></p>
<h2 style="text-align: left;">18-19/05/2021</h2>
<p></p>
<ul style="text-align: left;">
  <li>
    Viết các chức năng cơ bản theo website&nbsp;<a
      href="https://c4w.herokuapp.com"
      target="_blank"
      >https://c4w.herokuapp.com</a
    >&nbsp;(web chính chủ của thầy).
  </li>
</ul>
<p></p>