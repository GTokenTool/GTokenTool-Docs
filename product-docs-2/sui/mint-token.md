---
description: "Mint thêm token trên Sui: vào trang quản lý token để mint thêm cho token đã phát hành."
---

# Hướng dẫn mint token trên chuỗi Sui

Trang quản lý token Sui của GTokenTool có sẵn chức năng mint: mở 「Quản lý token」, tìm hoặc chọn token rồi chuyển thẳng sang tab 「Mint token」là mint thêm được, không cần vào trang khác. Có thể mint một lần cho nhiều địa chỉ, tiện cho việc chia thưởng và bổ sung thanh khoản.

Phí dịch vụ nền tảng là **1 SUI / lệnh** (lấy theo hiển thị trên trang), Gas on-chain trả riêng.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Trong ví nên có sẵn ít nhất **2 SUI**: phí dịch vụ 1 SUI, cộng thêm Gas on-chain.
3. Ví đang dùng phải còn quyền mint thêm của token đó (TreasuryCap).

## Các bước thao tác

### 1. Mở Quản lý token và kết nối ví

Quản lý token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Kiểm tra ở góc phải trên xem mạng đang là 「Mainnet」, nhấp 「Kết nối ví」, nên dùng Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Kết nối ví ở góc phải trên"><figcaption><p>Kiểm tra Mainnet ở góc phải trên rồi nhấp 「Kết nối ví」</p></figcaption></figure>

### 2. Tìm hoặc chọn token

Nhập địa chỉ token vào 「Tìm token」rồi nhấp 「Tìm」; cũng có thể nhấp thẳng token muốn thao tác trong 「Token của tôi」.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Tìm hoặc chọn token"><figcaption><p>Tìm token hoặc chọn từ 「Token của tôi」</p></figcaption></figure>

### 3. Chuyển sang 「Mint token」và điền địa chỉ, số lượng

Chọn token xong, nhấp tab 「Mint token」ở phía trên trang. Trong vùng nhập, điền 「địa chỉ,số lượng」theo từng dòng, hoặc nhấp 「Tải tệp lên」để nhập; số lượng có thể nhấp 「Tự thêm số lượng」để điền đồng loạt.

<figure><img src="../.gitbook/assets/en-sui2-manage-mint.png" alt="Thao tác quản lý token"><figcaption><p>Quản lý token: vùng thao tác của tab tương ứng</p></figcaption></figure>

### 4. Nhấp 「Mint」và xác nhận trong ví

Kiểm tra địa chỉ và số lượng (chú ý độ chính xác của token), nhấp nút mint, xác nhận giao dịch trong cửa sổ ví và thanh toán phí.

### 5. Xem kết quả

Giao dịch thành công, trang hiển thị mã giao dịch; nhấp vào mã để mở Suiscan xem giao dịch và kết quả mint thêm.

## Kết quả và lưu ý

* Trang hiển thị mã giao dịch và tra được giao dịch đó trên Suiscan là mint thêm thành công.
* Chỉ ví còn quyền mint thêm (TreasuryCap) mới mint được; quyền đã từ bỏ hoặc chuyển đi thì không thao tác được.
* Số lượng mint thêm được quy đổi theo độ chính xác của token, kiểm tra độ chính xác trước khi điền để tránh mint thừa hoặc thiếu.
* Phí dịch vụ lấy theo hiển thị trên trang (hiện là 1 SUI / lệnh), Gas on-chain trả riêng.

## Câu hỏi thường gặp

### Q: Chỗ mint nằm ở đâu?

**A:** Mở 「Quản lý token」, tìm hoặc chọn token rồi nhấp tab 「Mint token」ở phía trên trang là được, không cần vào trang riêng.

### Q: Có mint một lần cho nhiều địa chỉ được không?

**A:** Được. Điền 「địa chỉ,số lượng」theo từng dòng, mỗi dòng một địa chỉ, ký một lần là xong.

### Q: Vì sao nút mint không bấm được?

**A:** Thường là do chưa chọn token, chưa kết nối ví, hoặc ví hiện tại không có quyền mint thêm của token đó.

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
