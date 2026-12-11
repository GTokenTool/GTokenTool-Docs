---
description: "Từ bỏ quyền trên Sui: từ bỏ quyền mint thêm hoặc quyền đóng băng ngay trên trang quản lý token."
---

# Hướng dẫn từ bỏ quyền trên chuỗi Sui

Trang quản lý token Sui của GTokenTool có sẵn chức năng 「Từ bỏ quyền」: mở 「Quản lý token」, tìm hoặc chọn token rồi chuyển sang tab 「Từ bỏ quyền」, tích chọn quyền muốn bỏ và gửi là xong, không cần vào trang khác. Từ bỏ quyền là thao tác không thể đảo ngược, hãy xác nhận đúng token và loại quyền trước khi gửi.

Thao tác này **không thu phí dịch vụ (phí 0 SUI)**, chỉ trả Gas on-chain.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Trong ví có một ít SUI để trả Gas on-chain.
3. Ví hiện tại phải giữ quyền cần bỏ (mint thêm / đóng băng).

## Các bước thao tác

### 1. Mở Quản lý token và kết nối ví

Quản lý token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Kiểm tra ở góc phải trên xem mạng đang là 「Mainnet」, nhấp 「Kết nối ví」, nên dùng Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Kết nối ví ở góc phải trên"><figcaption><p>Kiểm tra Mainnet ở góc phải trên rồi nhấp 「Kết nối ví」</p></figcaption></figure>

### 2. Tìm hoặc chọn token

Nhập địa chỉ token vào 「Tìm token」rồi nhấp 「Tìm」, hoặc nhấp thẳng token muốn thao tác trong 「Token của tôi」.

<figure><img src="../.gitbook/assets/sui-manage-revoke-pick.png" alt="Tìm hoặc chọn token"><figcaption><p>Tìm token hoặc chọn từ 「Token của tôi」</p></figcaption></figure>

### 3. Chuyển sang 「Từ bỏ quyền」và tích quyền

Nhấp tab 「Từ bỏ quyền」ở phía trên trang, trang sẽ hiển thị địa chỉ token hiện tại và hai công tắc:

* **Từ bỏ quyền đóng băng**
* **Từ bỏ quyền mint thêm**

Tích chọn theo nhu cầu, kiểm tra rồi nhấp 「Từ bỏ quyền đã chọn」. Trang sẽ nhắc 「Thao tác này không thể đảo ngược, chỉ nên bỏ những quyền chắc chắn không dùng nữa」.

<figure><img src="../.gitbook/assets/en-sui2-manage-revoke.png" alt="Thao tác quản lý token"><figcaption><p>Quản lý token: vùng thao tác của tab tương ứng</p></figcaption></figure>

### 4. Xác nhận trong ví

Xác nhận giao dịch trong cửa sổ ví. Phí là 0 SUI, chỉ cần Gas on-chain.

## Kết quả và lưu ý

* Từ bỏ quyền là **thao tác không thể đảo ngược**: bỏ quyền mint thêm thì không mint thêm được nữa, bỏ quyền đóng băng thì không đóng băng hay bỏ đóng băng địa chỉ được nữa.
* Chỉ ví còn giữ quyền tương ứng mới thực hiện được; quyền đã chuyển đi thì không thao tác được.
* Xác nhận đúng token và loại quyền trước khi gửi, tránh bỏ nhầm ảnh hưởng đến vận hành về sau.
* Phí dịch vụ của thao tác này là 0 SUI, chỉ cần Gas on-chain.

## Câu hỏi thường gặp

### Q: Chỗ từ bỏ quyền nằm ở đâu?

**A:** Mở 「Quản lý token」, chọn token rồi nhấp tab 「Từ bỏ quyền」là được, không cần vào trang riêng.

### Q: Từ bỏ quyền rồi có lấy lại được không?

**A:** Không. Quyền trên chuỗi đã bỏ thì không khôi phục được, hãy xác nhận đúng token và loại quyền trước khi thao tác.

### Q: Bỏ quyền mint thêm và bỏ quyền đóng băng khác nhau thế nào?

**A:** Bỏ quyền mint thêm thì không tạo token mới được nữa; bỏ quyền đóng băng thì không đóng băng hay bỏ đóng băng địa chỉ được nữa. Hai quyền có thể bỏ riêng.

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
