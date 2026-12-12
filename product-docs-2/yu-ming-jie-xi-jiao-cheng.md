---
description: "Mua tên miền trên GoDaddy và trỏ về site IDO."
---

# Hướng dẫn trỏ tên miền

Bài này gồm hai phần: mua tên miền trên GoDaddy, trỏ tên miền về site IDO của GTokenTool, cuối cùng gắn tên miền trong bảng điều khiển IDO.

## Chuẩn bị

1. Một tài khoản GoDaddy và phương thức thanh toán dùng được.
2. Một dự án IDO đã tạo xong (trong bảng điều khiển mở được “Cài đặt tên miền”).
3. Tên miền đã tính sẵn, ví dụ `thuong-hieu-cua-ban.com`.

## Phần một: mua tên miền trên GoDaddy

### 1. Mở website GoDaddy, đăng ký tài khoản

[Nhấp để vào website GoDaddy](https://www.godaddy.com/)

### 2. Kéo xuống cuối trang, chọn phương thức thanh toán

<figure><img src="../.gitbook/assets/image (384).png" alt=""><figcaption><p>Chọn phương thức thanh toán</p></figcaption></figure>

### 3. Chọn tên miền muốn mua, thêm vào giỏ hàng

<figure><img src="../.gitbook/assets/image (383).png" alt=""><figcaption><p>Chọn tên miền</p></figcaption></figure>

### 4. Nhấp tiếp tục, vào giỏ hàng

<figure><img src="../.gitbook/assets/image (385).png" alt=""><figcaption><p>Vào giỏ hàng</p></figcaption></figure>

### 5. Nhấp “Tôi đã sẵn sàng thanh toán”

<figure><img src="../.gitbook/assets/image (388).png" alt=""><figcaption><p>Sẵn sàng thanh toán</p></figcaption></figure>

### 6. Hoàn tất thanh toán

Làm theo hướng dẫn trên trang để thanh toán; tên miền sẽ xuất hiện trong “Sản phẩm của tôi”.

## Phần hai: trỏ tên miền về site IDO

### 1. Mở trang “Sản phẩm của tôi”

[Nhấp để vào trang Sản phẩm của tôi](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src="../.gitbook/assets/image (389).png" alt=""><figcaption><p>Sản phẩm của tôi</p></figcaption></figure>

### 2. Chọn tên miền vừa mua, nhấp DNS

<figure><img src="../.gitbook/assets/image (390).png" alt=""><figcaption><p>Vào phần cài đặt DNS</p></figcaption></figure>

### 3. Nhấp “Thêm bản ghi mới”

<figure><img src="../.gitbook/assets/image (391).png" alt=""><figcaption><p>Thêm bản ghi mới</p></figcaption></figure>

### 4. Điền bản ghi theo hình, nhấp lưu

* Loại: `CNAME`
* Tên: `ido`
* Giá trị: `dns.gtokentool.com`

<figure><img src="../.gitbook/assets/image (393).png" alt=""><figcaption><p>Điền bản ghi CNAME</p></figcaption></figure>

### 5. Gắn tên miền trong bảng điều khiển IDO

Mở “Cài đặt tên miền” trong bảng điều khiển IDO, nhập `ido.` + tên miền của bạn (ví dụ `ido.example.com`), nhấp xác nhận.

<figure><img src="../.gitbook/assets/image (394).png" alt=""><figcaption><p>Gắn tên miền trong bảng điều khiển</p></figcaption></figure>

### 6. Chờ phân giải có hiệu lực

Tên miền mới mua có thể mất khoảng 1 giờ để có hiệu lực, thường khoảng 10 phút. Có hiệu lực rồi thì mở `ido.` + tên miền của bạn là vào được site IDO.

## Kết quả và lưu ý

* Loại bản ghi dùng `CNAME`, đừng điền thành bản ghi A; giá trị cố định là `dns.gtokentool.com`.
* Tên bản ghi chỉ điền `ido`, không kèm đuôi tên miền; trong bảng điều khiển thì gắn địa chỉ đầy đủ `ido.` + tên miền của bạn.
* Tên miền mới cần thời gian phân giải, 10 phút đến 1 giờ đều bình thường; trong lúc chờ đừng sửa bản ghi liên tục.
* Quá 1 giờ vẫn không mở được thì kiểm tra xem CNAME đã lưu thành công chưa, rồi phản hồi trong nhóm Telegram chính thức.

## Câu hỏi thường gặp

### Q: Trỏ tên miền mất bao lâu mới có hiệu lực?

**A:** Thường khoảng 10 phút, tên miền mới có thể cần tới 1 giờ.

### Q: Giá trị CNAME điền gì?

**A:** Cố định là `dns.gtokentool.com`; tên bản ghi điền `ido`.

### Q: Vì sao gắn rồi vẫn không mở được?

**A:** Chờ DNS có hiệu lực trước, rồi xác nhận trong bảng điều khiển đang gắn `ido.` + tên miền của bạn, và bản ghi CNAME không bị bản ghi khác che mất.

## Kết nối GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Cộng đồng Telegram**: [Tham gia nhóm chính thức](https://t.me/gtokentool)
* **Twitter (X)**: [Theo dõi tin mới nhất](https://x.com/gtokentool)
* **Tài liệu chính thức**: [Xem tài liệu GitBook](https://docs.gtokentool.com/)
* **Mã nguồn mở**: [Truy cập kho GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video hướng dẫn**: [Đăng ký kênh YouTube](https://www.youtube.com/@GTokenTool)

> **Cảnh báo rủi ro và miễn trừ trách nhiệm**
>
> GTokenTool bảo lưu quyền sửa đổi, thay đổi hoặc hủy bỏ thông báo này bất cứ lúc nào theo toàn quyền quyết định của mình vì bất kỳ lý do gì, không cần thông báo trước.
>
> Thông tin trên chỉ mang tính tham khảo; GTokenTool không đưa ra bất kỳ khuyến nghị hay bảo đảm nào về bất kỳ tài sản ảo, sản phẩm hoặc hoạt động khuyến mại nào trên nền tảng. Giá tài sản ảo biến động rất mạnh, đầu tư và giao dịch tài sản ảo có rủi ro rất lớn. **Hãy đầu tư thận trọng.**
