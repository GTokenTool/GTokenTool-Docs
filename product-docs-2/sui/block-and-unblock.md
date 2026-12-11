---
description: "Chặn và bỏ chặn trên Sui: đóng băng hoặc bỏ đóng băng tài khoản ngay trên trang quản lý token."
---

# Hướng dẫn chặn và bỏ chặn trên chuỗi Sui

Trang quản lý token Sui của GTokenTool có sẵn chức năng đóng băng và bỏ đóng băng: mở 「Quản lý token」, tìm hoặc chọn token rồi chuyển sang tab 「Đóng băng tài khoản / Bỏ đóng băng tài khoản」là có thể đưa địa chỉ vào hoặc ra khỏi danh sách đen, đồng thời hỗ trợ chặn toàn bộ / bỏ chặn toàn bộ, không cần vào trang khác.

Điều kiện là token đã bật tính năng danh sách đen lúc phát hành và ví quản lý còn giữ quyền đóng băng tương ứng. Phí dịch vụ nền tảng là **1 SUI / lệnh**, Gas on-chain trả riêng.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Trong ví nên có sẵn ít nhất **2 SUI**: phí dịch vụ 1 SUI, cộng thêm Gas on-chain.
3. Token phải bật tính năng 「Danh sách đen」lúc phát hành và ví hiện tại còn quyền đóng băng.

## Các bước thao tác

### 1. Mở Quản lý token và kết nối ví

Quản lý token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Kiểm tra ở góc phải trên xem mạng đang là 「Mainnet」, nhấp 「Kết nối ví」, nên dùng Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Kết nối ví ở góc phải trên"><figcaption><p>Kiểm tra Mainnet ở góc phải trên rồi nhấp 「Kết nối ví」</p></figcaption></figure>

### 2. Tìm hoặc chọn token

Nhập địa chỉ token vào 「Tìm token」rồi nhấp 「Tìm」, hoặc nhấp thẳng token muốn thao tác trong 「Token của tôi」.

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="Tìm hoặc chọn token"><figcaption><p>Tìm token hoặc chọn từ 「Token của tôi」</p></figcaption></figure>

### 3. Đóng băng tài khoản (chặn địa chỉ)

Nhấp tab 「Đóng băng tài khoản」, nhập địa chỉ muốn chặn vào ô 「Địa chỉ」:

* **Chặn**: đưa địa chỉ đó vào danh sách đen
* **Chặn toàn bộ**: chặn toàn bộ giao dịch của token này trong một lần, phù hợp khi cần cắt lỗ khẩn cấp
* **Bỏ chặn toàn bộ**: khôi phục giao dịch toàn bộ

<figure><img src="../.gitbook/assets/en-sui2-manage-freeze.png" alt="Thao tác quản lý token"><figcaption><p>Quản lý token: vùng thao tác của tab tương ứng</p></figcaption></figure>

Kiểm tra địa chỉ rồi nhấp nút tương ứng, xác nhận giao dịch trong cửa sổ ví (phí 1 SUI).

### 4. Bỏ đóng băng tài khoản (bỏ chặn)

Nhấp tab 「Bỏ đóng băng tài khoản」, nhập địa chỉ cần bỏ chặn, nhấp 「Bỏ chặn」rồi xác nhận trong ví.

<figure><img src="../.gitbook/assets/en-sui2-manage-unfreeze.png" alt="Thao tác quản lý token"><figcaption><p>Quản lý token: vùng thao tác của tab tương ứng</p></figcaption></figure>

### 5. Xem kết quả

Thao tác thành công, trang hiển thị mã giao dịch; nhấp vào mã để mở Suiscan xem kết quả.

## Kết quả và lưu ý

* Thao tác thành công sẽ hiển thị mã giao dịch và tra được giao dịch đó trên Suiscan.
* Địa chỉ bị chặn không chuyển vào hay chuyển ra được token này; bỏ chặn xong sẽ trở lại bình thường.
* Chỉ token đã bật danh sách đen lúc phát hành và ví quản lý còn quyền đóng băng mới thực hiện được.
* Phí dịch vụ là **1 SUI / lệnh** (lấy theo hiển thị trên trang), Gas on-chain trả riêng; chặn toàn bộ và chặn thường tính phí riêng.

## Câu hỏi thường gặp

### Q: Chỗ chặn địa chỉ nằm ở đâu?

**A:** Mở 「Quản lý token」, chọn token rồi nhấp tab 「Đóng băng tài khoản」hoặc 「Bỏ đóng băng tài khoản」, không cần vào trang riêng.

### Q: Vì sao báo không chặn được?

**A:** Token phải bật tính năng 「Danh sách đen」lúc phát hành và ví hiện tại phải còn quyền đóng băng; thiếu một trong hai là không được.

### Q: Chặn rồi có khôi phục được không?

**A:** Được. Chuyển sang 「Bỏ đóng băng tài khoản」, nhập địa chỉ đó và gửi một lần là xong.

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
