---
description: "Cài và dùng ví Sui Wallet (hiện có tên Slush): tiện ích trình duyệt và bản điện thoại."
---

# Hướng dẫn cài và dùng ví Sui Wallet

Sui Wallet là ví chính thức của Sui, nay đã đổi tên thành **Slush**, có cả tiện ích trình duyệt và ứng dụng điện thoại. Ví quản lý SUI cùng các token Sui, kết nối được với DApp và cho phép chuyển giữa Mainnet, Testnet và Devnet.

Bài này hướng dẫn cài đặt với tiện ích chính thức và bản điện thoại. Nếu muốn dùng ví tiện ích khác, hãy lưu ý Suiet đã ngừng dịch vụ từ tháng 11/2026 nên không còn được khuyến nghị.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Dùng Chrome hoặc trình duyệt nền Chromium, hoặc thiết bị Android có Google Play.
2. Mạng truy cập được Chrome Web Store hoặc Google Play.
3. Chuẩn bị cách sao lưu cụm từ khôi phục ngoại tuyến; mật khẩu dùng để mở khóa ví, cụm từ khôi phục dùng để phục hồi ví, cả hai đều phải giữ cẩn thận.

## Các bước thao tác

### 1. Cài tiện ích ví chính thức

Mở Chrome Web Store, tìm `Sui Wallet` hoặc `Slush`, chọn bản chính thức rồi nhấp “Thêm vào Chrome”:

[https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil](https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil)

Cài xong, mở ví từ thanh tiện ích ở góc phải trên trình duyệt:

<figure><img src="../.gitbook/assets/en-sui4-slush-welcome.png" alt="Trang chào mừng ví Slush"><figcaption><p>Trang chào mừng Slush (trước là Sui Wallet)</p></figcaption></figure>

### 2. Tạo hoặc nhập tài khoản

Nhấp `Get started`, bạn có thể đăng nhập bằng số điện thoại/email, hoặc nhấp `Skip` để bỏ qua và vào phần chọn cách tạo tài khoản:

* **Social login**: đăng nhập bằng Google, Apple, Facebook hoặc Twitch
* **Passphrase**: tạo hoặc nhập cụm 12 từ khôi phục (khuyến nghị, ví do bạn tự nắm giữ)
* **Private key**: nhập tài khoản có sẵn bằng private key
* **Ledger**: kết nối ví cứng

<figure><img src="../.gitbook/assets/en-sui4-slush-choose-account.png" alt="Chọn cách tạo tài khoản"><figcaption><p>Chọn cách tạo tài khoản: đăng nhập mạng xã hội / cụm 12 từ / private key / Ledger</p></figcaption></figure>

### 3. Sao lưu cụm từ khôi phục và đặt mật khẩu

Chọn `Passphrase → Create`, ví sẽ tạo cụm khôi phục gồm 12 từ. Hãy chép theo đúng thứ tự ra nơi ngoại tuyến, không chụp màn hình, không gửi qua công cụ chat; lưu xong tích `I saved my passphrase` rồi nhấp `Next`.

<figure><img src="../.gitbook/assets/sui-wallet-passphrase.png" alt="Lưu cụm 12 từ khôi phục"><figcaption><p>Lưu cụm 12 từ khôi phục (ảnh minh họa, các từ đã được che)</p></figcaption></figure>

Tiếp theo đặt mật khẩu ví: mật khẩu dùng để mở khóa ví và xác nhận giao dịch, không thể thay cụm từ khôi phục để phục hồi ví.

### 4. Giao diện chính của ví

Tạo xong sẽ vào trang chính của ví, bên trái là `Home / Earn / Activity / Apps / Profile`, góc trái dưới hiển thị địa chỉ hiện tại, nhấp biểu tượng sao chép để lấy địa chỉ đầy đủ.

<figure><img src="../.gitbook/assets/sui-wallet-home.png" alt="Trang chính ví Slush"><figcaption><p>Giao diện chính của ví (ảnh minh họa ở môi trường Devnet)</p></figcaption></figure>

### 5. Chuyển mạng (cho nhà phát triển)

Nhấp `Profile` → `Network` ở góc trái dưới để chuyển giữa `Mainnet / Testnet / Devnet`:

<figure><img src="../.gitbook/assets/sui-wallet-network.png" alt="Chuyển mạng"><figcaption><p>Profile → Network để chuyển Mainnet / Testnet / Devnet</p></figcaption></figure>

* Phát hành và giao dịch thật hãy dùng `Mainnet`.
* SUI test của Testnet/Devnet lấy từ faucet chính thức của Sui: [https://faucet.sui.io/](https://faucet.sui.io/).

### 6. Dùng bản điện thoại

Ví chính thức đã đổi hẳn tên thành **Slush** (trước là Sui Wallet):

* Người dùng Android tìm “Slush”trên Google Play; người dùng iOS tìm “Slush”trên App Store.
* Bản Sui Wallet cũ sẽ ngừng hỗ trợ từ **17/02/2026**, hãy dùng bản Slush mới.
* Quy trình tạo tài khoản trên điện thoại giống tiện ích: chọn “Passphrase”để tạo hoặc nhập tài khoản 12 từ (cũng có thể đăng nhập mạng xã hội/nhập private key), lưu cụm khôi phục và đặt mật khẩu.
* Nhà phát triển chuyển Mainnet / Testnet / Devnet ở “Profile → Network”; SUI test lấy từ faucet chính thức của Sui: [https://faucet.sui.io/](https://faucet.sui.io/).

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-welcome.png" alt="Trang chào mừng Slush bản điện thoại"><figcaption><p>Slush bản điện thoại: trang chào mừng</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-create.png" alt="Tạo tài khoản trên Slush bản điện thoại"><figcaption><p>Slush bản điện thoại: chọn cách tạo tài khoản</p></figcaption></figure>

## Kết quả và lưu ý

* Giữ an toàn cả mật khẩu và cụm từ khôi phục: mật khẩu để mở khóa, cụm từ để phục hồi, mất là không lấy lại được.
* Cài tiện ích xong, quay lại trang GTokenTool nhấp “Kết nối ví”, chọn Sui Wallet (Slush) là kết nối được.
* SUI trên testnet không có giá trị thật; phát hành và giao dịch trên mainnet cần SUI thật.
* Ví chính thức đã đổi tên thành Slush, khi cài tìm `Sui Wallet` hay `Slush` đều được.
* Nên thao tác trên thiết bị đáng tin cậy, không tạo ví trong cửa sổ ẩn danh hay trên máy tính công cộng.

## Câu hỏi thường gặp

### Q: Sui Wallet và Slush có quan hệ gì?

**A:** Cùng một ví chính thức, Slush là tên thương hiệu mới; tiện ích và bản điện thoại đều do cùng một đội phát triển.

### Q: Ví Suiet còn dùng được không?

**A:** Không. Suiet đã ngừng dịch vụ từ 14/11/2026, tiện ích Chrome đã gỡ; hãy chuyển sang Sui Wallet (Slush) hoặc ví khác hỗ trợ Sui.

### Q: SUI lấy từ faucet dùng được không?

**A:** Chỉ dùng được trên Testnet / Devnet, không có giá trị thật; phát hành trên mainnet cần SUI thật.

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
