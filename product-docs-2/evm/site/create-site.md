---
description: "Tạo website chính thức: điền thông tin dự án, chọn mẫu, tự sinh nội dung, kiểm tra chất lượng rồi phát hành."
---

# Tạo website chính thức

Tại trang [Tạo website](https://www.gtokentool.com/site/new?chainId=56), bên trái điền thông tin dự án, bên phải xem trước theo thời gian thực. Điền địa chỉ hợp đồng là tự đọc tên token, ký hiệu và độ chính xác; nội dung được sinh sẵn một bản, sửa đến khi ưng và kiểm tra chất lượng xanh hết thì nhấp phát hành, bạn có website riêng `{tiền tố}.gtokensite.com`.

Hiện tại phát hành miễn phí; tên miền riêng phải tự mua và tự cấu hình DNS.

## Chuẩn bị

1. Một ví trình duyệt: MetaMask hoặc ví EVM bất kỳ. Website thuộc theo địa chỉ ví, lưu nháp, phát hành và xóa đều phải ký; ví watch không ký được.
2. Thông tin dự án: tên dự án (tối đa 6 ký tự) và một câu giới thiệu; để trống phần giới thiệu thì hệ thống tự bổ sung theo dữ liệu on-chain.
3. Địa chỉ hợp đồng (tùy chọn): điền là tự đọc tên token, ký hiệu và độ chính xác; không điền vẫn tạo được site, chỉ là trang không hiển thị dữ liệu token.
4. Tiền tố tên miền: chỉ dùng chữ cái, chữ số và dấu gạch nối, ai đăng ký trước được trước; địa chỉ truy cập mặc định là `{tiền tố}.gtokensite.com`. Tên miền riêng phải tự mua và thêm một bản ghi CNAME trong DNS: host `www`, giá trị `sites.gtokentool.com`.
5. Mẫu và giao diện: 3 bộ mẫu (Coral Chain, Cartoon Token, Field Journal), mỗi bộ 3 theme; Logo tùy chọn, không điền thì dùng chữ cái đầu tên dự án để tạo ô giữ chỗ.

## Các bước thao tác

### 1. Kết nối ví

Mở trang phát hành và kết nối ví; góc phải trên hiện địa chỉ ví thì 「Ví sở hữu」 sẽ hiển thị địa chỉ đó, mọi lần lưu và phát hành sau này đều dùng ví này ký.

<figure><img src="../../.gitbook/assets/site-form-2026-12.png" alt=""><figcaption><p>Bên trái điền thông tin, bên phải xem trước theo thời gian thực</p></figcaption></figure>

### 2. Điền thông tin dự án

Lần lượt điền tên dự án, địa chỉ hợp đồng (tùy chọn), mạng, loại dự án và một câu giới thiệu, rồi điền tiền tố tên miền hoặc nhấp 「Điền theo tên dự án」, cần thì tải Logo lên.

### 3. Chọn mẫu và giao diện

Trong 「Mẫu」 nhấp một bộ mẫu, rồi chọn bảng màu trong 「Giao diện」. Danh sách kiểm tra bên phải sẽ kiểm tra đồng thời mẫu, nội dung, tên dự án, tuân thủ và SEO.

<figure><img src="../../.gitbook/assets/site-templates-2026-12.png" alt=""><figcaption><p>3 bộ mẫu, 3 giao diện, nhấp một cái là đổi</p></figcaption></figure>

### 4. Chỉnh nội dung, SEO và thông tin liên hệ

「Nội dung」「SEO」「Thông tin liên hệ」mặc định đã được sinh sẵn, mở ra là sửa được; để trống thông tin liên hệ vẫn phát hành được, điền thì hiển thị ở chân trang website. Bước kiểm tra tuân thủ sẽ chặn các từ rủi ro kiểu cam kết lợi nhuận.

### 5. Điền tên miền và phát hành

Trong 「Phát hành」 xác nhận tiền tố tên miền phụ; muốn dùng tên miền riêng thì điền tên miền riêng và thêm CNAME ở nhà cung cấp tên miền theo hướng dẫn.

Nhấp 「Phát hành website」(hoặc 「Lưu nháp」trước), ký trong ví. Chỉ nên phát hành khi kiểm tra chất lượng xanh hết; phát hành xong địa chỉ là `{tiền tố}.gtokensite.com`.

<figure><img src="../../.gitbook/assets/site-publish-2026-12.png" alt=""><figcaption><p>Tên miền phụ, tên miền riêng và nút phát hành</p></figcaption></figure>

## Kết quả và lưu ý

* Địa chỉ mặc định là `{tiền tố}.gtokensite.com`; tên miền riêng phải chờ DNS có hiệu lực, thường 10 phút, tên miền mới đăng ký lâu nhất khoảng 1 giờ.
* Sửa nháp rồi phát hành lại, site đang chạy sẽ cập nhật từ cùng một dự án, không phải tạo site mới.
* Site thuộc theo ví, đổi ví là không thấy site của người khác; xóa cũng cần ví ký.
* Bản thân việc phát hành miễn phí; tên miền riêng và phí gia hạn bạn tự lo.
* Trong nội dung đừng viết cam kết lợi nhuận, bảo toàn vốn…, bước kiểm tra tuân thủ sẽ chặn.

## Câu hỏi thường gặp

### Q: Có phải biết viết web không?

**A:** Không. Chọn mẫu, điền thông tin dự án, trang tự sinh, nội dung thì tự sửa được.

### Q: Nội dung trên trang lấy từ đâu?

**A:** Tên, ký hiệu, tổng cung và địa chỉ hợp đồng đều đọc từ chuỗi, nên trang không bao giờ lệch với hợp đồng.

### Q: Công cụ tìm kiếm có index không?

**A:** Có. Trang xuất HTML thật, có meta riêng, trước khi phát hành còn chạy kiểm tra SEO.

### Q: Phát hành rồi có sửa được không?

**A:** Được. Sửa nháp rồi phát hành lại, site đang chạy cập nhật từ cùng một dự án.

### Q: Cấu hình tên miền riêng thế nào?

**A:** Tự mua tên miền, thêm CNAME trong DNS: host `www`, giá trị `sites.gtokentool.com`; DNS có hiệu lực thì tên miền này mới mở được website.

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
