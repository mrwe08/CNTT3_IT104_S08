# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Nguyễn Thế Huy
Lớp: CNTT3

Mỗi dòng là một đoạn mã bạn đã soát (ghi tệp và dòng). Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được: tên mục của script, thông báo của trình kiểm W3C, quy tắc bị gạch ngang trong ngăn Styles, giá trị trong ngăn Computed (`position`, `top`, `height`...), số đo của hình hộp trong ngăn Computed, vị trí phần tử sau khi cuộn ở chế độ thiết bị 390 px.

W3C: chưa chạy được trong môi trường này. Không có trình kiểm W3C cục bộ; không tải mã nguồn và số điện thoại trong trang lên dịch vụ bên ngoài. HTML Tidy cục bộ là bản 2006, không hỗ trợ các thẻ HTML5 đang dùng nên không được coi là kết quả W3C.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `href` Google Fonts (`index.html`, dòng 9) | Sửa | Dấu `&` trong URL cần ghi thành `&amp;` trong thuộc tính HTML | HTML Tidy cục bộ báo `unescaped &` ở dòng 9; đã đổi sang `&amp;` |
| Quy tắc reset (`css/style.css`, dòng 2 đến 6) | Giữ | Đúng yêu cầu; thẻ 20rem tính cả đệm và viền | Script: mục `css_reset` đạt; Computed: `box-sizing: border-box`, thẻ rộng 320px |
| `.site-header` (`css/style.css`, dòng 17 đến 23) | Sửa | Thiếu tọa độ nên header trôi khỏi mép trên khi cuộn | Script ban đầu: `Chưa đạt` ở dòng 18; Computed cũ `top: auto`, cuộn 600px thì `headerTop: -600`; sau sửa Computed `top: 0px`, cuộn hết trang thì `headerTop: 0` |
| `.product-list` và `.product-card` (`css/style.css`, ban đầu dòng 70 đến 84; hiện dòng 70 đến 79) | Sửa | Nhãn sale cần định vị theo từng thẻ, không theo cả danh sách | Trước sửa, hai nhãn cùng tọa độ `(276.27, 342.77)` ở 390px; sau sửa, tọa độ dọc của chúng lần lượt khớp với đầu từng thẻ (398.17px và 763.86px) |
| `height: 22rem` trong `.product-card` (ban đầu `css/style.css`, dòng 77) | Sửa | Chiều cao cố định làm giá cốc nằm ngoài thẻ | Trước sửa ở 390px: đáy giá 1514.66px, đáy thẻ 1489.17px; sau sửa thẻ cốc cao theo nội dung 394.48px, giá còn trong thẻ |
| Màu chữ và cỡ chữ (`css/style.css`, dòng 8 đến 13, 87 đến 103) | Giữ | Đúng màu và cỡ trong bảng yêu cầu, không tự ý đổi thiết kế | Script: mục `co_chu_rem` và `mau_hex` đạt; Computed: thân trang `16px`, mô tả `15px`, giá `18px`; phép tính tương phản cho kết quả thấp nhất `5.18:1` |
| Ảnh sản phẩm (`index.html`, dòng 30, 38, 45) | Giữ | Có mô tả thay thế và kích thước; không gây cuộn ngang ở hai khổ cần kiểm | Script: mục `moi_anh_va_lien_ket` đạt; trình duyệt: `scrollWidth` bằng `390px` ở màn 390px và `1280px` ở màn 1280px |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, hình hộp) | So với yêu cầu ở 390 px và 1280 px, có cuộn trang |
|---|---|---|---|---|
| `index.html`, dòng 9: `&` trong URL Google Fonts | Không | Lỗi web | Không ghi nhận bằng DevTools | Không ảnh hưởng kích thước trang |
| `css/style.css`, dòng 18: thiếu `top` cho sticky | Có: `Chưa đạt`, thiếu tọa độ | Lỗi web | Có: Computed `top: auto`; sau cuộn header ở `-600px` | Có: header không còn ở mép trên khi cuộn |
| `css/style.css`, `.product-list`/`.product-card`: điểm tựa nhãn sale | Không | Lỗi web | Có: cả hai nhãn cùng tọa độ; sau sửa mỗi nhãn đi theo một thẻ | Có: sai vị trí ở cả 390px và 1280px |
| `css/style.css`, ban đầu dòng 77: thẻ cao cố định | Không | Lỗi web | Có: giá cuối thẻ cốc vượt đáy thẻ 25.49px | Có: chữ/giá không nằm gọn trong thẻ ở 390px |

## Việc dùng AI

- Tôi đã hỏi: Đối chiếu HTML/CSS với bảng yêu cầu, dùng script và phép đo trình duyệt để tìm lỗi rồi sửa mã và ghi nhật ký.
- Đề xuất tôi giữ: thêm `top: 0` cho header sticky, đặt `.product-card` làm điểm tựa nhãn, bỏ chiều cao cố định; kiểm chứng bằng script và số đo Computed/hình hộp ở 390px và 1280px.
- Đề xuất tôi loại: đổi màu/cỡ chữ hoặc dùng Flexbox, Grid, `float`, hay media query; các lựa chọn đó trái bảng thiết kế hoặc điều kiện đề bài.
