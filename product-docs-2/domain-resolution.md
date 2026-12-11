---
description: Mua tên miền trên GoDaddy và trỏ CNAME tới GTokenTool.
icon: globe
---

# Hướng dẫn phân giải tên miền

## Mua tên miền trên GoDaddy

### 1. Mở GoDaddy và tạo tài khoản

[Đến GoDaddy](https://www.godaddy.com/vi-vn)

![Trang chủ GoDaddy tiếng Việt và ô tìm miền](.gitbook/assets/domain-godaddy-home-vi.png)

Trang chủ GoDaddy（Việt Nam - Tiếng Việt）. Điều hướng: Miền, Website, Email, Dịch vụ lưu trữ. Ô tìm: “Nhập miền bạn muốn”. Nút: **Tìm kiếm miền**. Góc phải: **Đăng nhập**.

### 2. Xem chân trang（ngôn ngữ và liên kết pháp lý）

Chân trang công khai hiện tại hiển thị bộ chọn ngôn ngữ/tiền tệ và liên kết pháp lý. **Không có logo phương thức thanh toán** trên chân trang công khai（hay giỏ hàng chưa đăng nhập）. Đừng cuộn tìm icon thanh toán đã không còn.

![Chân trang GoDaddy（tiếng Việt）](.gitbook/assets/domain-godaddy-footer-vi.png)

Chân trang（tiếng Việt）: “Việt Nam - Tiếng Việt”, USD $, Pháp lý, Chính sách về quyền riêng tư, Cookie, “Không bán thông tin cá nhân của tôi.” Không có logo thanh toán.

### 3. Tìm miền bạn muốn

Nhập tên vào ô tìm kiếm. Ví dụ bên dưới chỉ dùng tên giả cho hướng dẫn.

![Kết quả tìm miền GoDaddy（tiếng Việt）](.gitbook/assets/domain-godaddy-search-vi.png)

Tìm kiếm tên miền（tiếng Việt）. Tab: KẾT QUẢ, LỊCH SỬ, YÊU THÍCH, MIỀN CAO CẤP. “TÊN MIỀN HAY”, **Thêm vào giỏ**. Giá trên màn hình theo ưu đãi hiện tại của GoDaddy.

### 4. Mở giỏ hàng

Sau khi chọn miền, mở giỏ. Giỏ công khai xem được khi chưa đăng nhập. **Dừng trước bước thanh toán.**

![Giỏ hàng GoDaddy（giao diện tiếng Anh）](.gitbook/assets/domain-godaddy-cart-en.png)

Ảnh giỏ công khai là tiếng Anh（Your Cart, Ready for Checkout）. Chưa mở form thanh toán/thẻ. Giỏ cũng không hiện logo phương thức thanh toán.

### 5. Thanh toán trên GoDaddy

Khi sẵn sàng, tiếp tục thanh toán trên GoDaddy. Hướng dẫn này không mô tả nhập thẻ hay hoàn tất mua.

## Trỏ miền tới GTokenTool

### 1. Sản phẩm của tôi và DNS cần đăng nhập

Mở [Sản phẩm của tôi](https://account.godaddy.com/products?go_redirect=disabled) khi chưa đăng nhập sẽ tới trang đăng nhập. **Sản phẩm của tôi, trình chỉnh DNS, thêm CNAME, lưu bản ghi không thể chụp nếu không có tài khoản GoDaddy.** Không bịa các màn đó.

![Tường đăng nhập GoDaddy（Sản phẩm của tôi）](.gitbook/assets/domain-godaddy-login-wall.png)

Sign In to Your Account - GoDaddy（tiếng Anh）. Chỉ xác nhận tường đăng nhập — chưa mở UI DNS.

Sau khi đăng nhập tài khoản của bạn: **My Products** → chọn miền → **DNS** → **Add New Record**.

### 2. Thêm CNAME（sau đăng nhập）

Trên trang DNS（bắt buộc đăng nhập）:

* **Type:** CNAME
* **Name:** `ido`
* **Value:** `dns.gtokentool.com`
* Lưu bản ghi.

### 3. Bảng điều khiển GTokenTool — cài đặt miền

Trong console GTokenTool, mở cài đặt miền, nhập `ido.miền-của-bạn` rồi xác nhận. **Bước console này cũng cần đăng nhập/ví trên site sản phẩm**, nên không có ảnh công khai.

### 4. Phân giải xong

Miền mới mua có thể mất khoảng một giờ để có hiệu lực（thường \~10 phút）. Sau đó mở `ido.miền-của-bạn` để vào trang IDO. Nếu quá một giờ vẫn lỗi, hãy liên hệ hỗ trợ.

### Kết nối với GTokenTool

* **💬 Cộng đồng Telegram**: [Tham gia nhóm chính thức](https://t.me/gtokentool)
* **🐦 X (Twitter)**: [Theo dõi cập nhật](https://x.com/gtokentool)
* **📚 Tài liệu**: [Đọc docs](https://docs.gtokentool.com/vi)
* **💻 Mã nguồn mở**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Video hướng dẫn**: [YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Cảnh báo rủi ro
>
> GTokenTool có thể sửa, thay đổi hoặc rút thông báo này bất kỳ lúc nào, vì bất kỳ lý do nào, không cần báo trước.
>
> Thông tin trên chỉ mang tính tham khảo. GTokenTool không khuyến nghị hay bảo đảm bất kỳ tài sản ảo, sản phẩm hay khuyến mãi nào trên nền tảng. Giá tài sản ảo biến động mạnh và giao dịch mang rủi ro lớn. **Hãy đầu tư thận trọng.**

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
