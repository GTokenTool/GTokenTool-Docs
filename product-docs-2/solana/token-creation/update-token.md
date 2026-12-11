---
description: Sửa tên, ký hiệu, Logo, mô tả và link mạng xã hội của token khi vẫn còn quyền cập nhật.
---

# Cập nhật thông tin token Solana

Bài này hướng dẫn cách sửa thông tin hiển thị trên chuỗi (metadata) của token đã phát hành, gồm tên, ký hiệu, Logo, mô tả, website và link mạng xã hội. Thường dùng khi dự án đổi nhận diện thương hiệu, thay Logo, hoặc sửa thông tin điền nhầm lúc tạo.

Có sửa được hay không phụ thuộc quyền cập nhật (Update Authority): chỉ khi lúc tạo token bạn không từ bỏ quyền cập nhật và ví đang kết nối đang giữ quyền đó thì mới sửa được. Quyền đã từ bỏ thì thông tin không đổi được nữa.

## Video hướng dẫn

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## Chuẩn bị

1. Ví Solana đang giữ quyền cập nhật của token đó.
2. Trong ví có đủ SOL để trả phí: cập nhật thông tin token tốn 0.05 SOL.
3. Địa chỉ token cần sửa, cùng tên, ký hiệu, Logo và tài liệu mới.

## Các bước thao tác

### 1. Vào trang cập nhật token và kết nối ví

Mở trang cập nhật token: [https://sol.gtokentool.com/zh-CN/Token/management/actions/update](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)

Kết nối ví và chọn nút mạng **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltok-meta-connect-modal.png" alt=""><figcaption><p>Kết nối ví và chọn mainnet</p></figcaption></figure>

### 2. Nhập token, kiểm tra quyền cập nhật

Nhập địa chỉ token, trang sẽ tải và hiển thị thông tin hiện tại của token.

<figure><img src="../../.gitbook/assets/en-soltok-meta-loaded.png" alt=""><figcaption><p>Nhập token để tải thông tin</p></figcaption></figure>

Nếu ví đang kết nối không có quyền cập nhật, phía dưới trang sẽ báo không sửa được. Khi đó hãy đổi sang ví đang giữ quyền cập nhật; còn nếu quyền cập nhật đã bị từ bỏ thì thông tin token đó không sửa được nữa.

<figure><img src="../../.gitbook/assets/en-soltok-meta-no-authority.png" alt=""><figcaption><p>Trang hiển thị khi không có quyền</p></figcaption></figure>

### 3. Điền thông tin token mới

Chắc chắn đã có quyền cập nhật thì điền thông tin mới theo nhu cầu:

**Tên token**: tên token (ví dụ GTEST), nhận tiếng Anh, tiếng Trung hoặc trộn cả hai, tối đa 32 ký tự.

**Ký hiệu**: tên viết tắt của token (ví dụ GTT), nhận tiếng Anh, tiếng Trung hoặc trộn cả hai, tối đa 10 ký tự.

**Logo**: ảnh đại diện của token, hiển thị trong ví và nhiều nơi khác; ảnh không quá 2M.

Các mục dưới đây không bắt buộc:

**Mô tả (không bắt buộc)**: phần giới thiệu về token.

**Website**: link trang chủ của dự án.

**Telegram**: link Telegram.

**Twitter**: link Twitter (X).

**Discord**: link Discord.

### 4. Nhấp "Xác nhận" để gửi thay đổi

Kiểm tra thông tin rồi nhấp "Xác nhận"; khi ví bật cửa sổ xác nhận giao dịch, nhấp "`Confirm`".

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>Xác nhận trong ví</p></figcaption></figure>

{% hint style="warning" %}
Thông thường ví bị trừ phí là thông tin đã được sửa xong. Nếu ví đã trừ phí mà trang vẫn báo sửa thất bại, đừng nhấp lại; hãy vào trình duyệt khối Solana tìm địa chỉ hợp đồng để xem thông tin đã đổi chưa.
{% endhint %}

### 5. Kiểm tra kết quả

Có thể xem thông tin token trong ví, hoặc tìm địa chỉ token trên [trình duyệt khối Solana](https://solscan.io/).

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>So sánh thông tin trên chuỗi</p></figcaption></figure>

## Kết quả và lưu ý

* Trình duyệt khối Solana hiển thị thông tin mới là đã sửa thành công. Dữ liệu trên chuỗi cập nhật ngay, còn phần hiển thị trong ví phải chờ ví thu thập lại dữ liệu.
* Chừng nào chưa từ bỏ quyền cập nhật thì về lý thuyết có thể sửa không giới hạn số lần. Nhưng vì sự ổn định lâu dài của dự án, nên thao tác thận trọng.

## Câu hỏi thường gặp

### Q: Qua GTokenTool có thể cập nhật những thông tin nào của token?

**A:** Có thể sửa metadata gồm tên đầy đủ, ký hiệu, Logo, mô tả và các link liên quan.

### Q: Cập nhật thông tin token tốn bao nhiêu phí?

**A:** Cập nhật thông tin token tốn 0.05 SOL.

### Q: Cập nhật thông tin token có hiệu lực ngay không?

**A:** Có. Dữ liệu trên chuỗi cập nhật tức thì, còn dữ liệu trong ví chỉ đổi sau khi ví thu thập lại.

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
