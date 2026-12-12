---
description: "Tạo NFT trên Solana: chọn chế độ NFT, tải ảnh lên, điền tên và mô tả, rồi thiết lập quyền."
---

# Tạo NFT Solana

Tính năng tạo NFT của GTokenTool dùng để mint NFT (token không thể thay thế) trên Solana: tải ảnh lên, điền tên, ký hiệu và mô tả, xác nhận là có một vật phẩm số duy nhất trên chuỗi. Công cụ theo chuẩn chính thức của Metaplex, không cần hiểu chi tiết giao thức hay viết code.

Phù hợp cho nghệ sĩ số công bố tác phẩm, dự án làm vé NFT hoặc thẻ hội viên, và người dùng thường muốn mint kỷ niệm phẩm on-chain của riêng mình. Cần bản có ảnh chụp từng bước theo giao diện thì xem [Cách tạo NFT trên Solana](solana-mint-nft.md).

## Video hướng dẫn

{% embed url="https://youtu.be/Ld5lywJEUQw?si=qwP-sdUb3izH-Psy" %}

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Phí dịch vụ nền tảng là 0.05 SOL. Cộng thêm tiền thuê tài khoản, phí mạng và các khoản linh tinh, ví thực tế cần chuẩn bị nhiều hơn 0.05 SOL, có thể khoảng 0.07 SOL; con số cụ thể lấy theo hiển thị trước khi gửi trên trang.
3. Chuẩn bị phần mềm vượt tường lửa (VPN/accelerator) để mạng ổn định.
4. Ảnh NFT (tải lên làm Logo) và thông tin liên quan.
5. Thao tác trên điện thoại thì dùng ví Phantom hoặc ví Web3 của OKX, đừng dùng ví TP: ví TP không tải Logo lên được.

## Các bước thao tác

### 1. Kết nối ví Phantom

Mở trang tạo token: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Nhấp "Kết nối ví", xác nhận kết nối trong ví, rồi chọn nút mạng **Main** (mainnet). Ảnh dưới minh họa bằng testnet; tạo thật thì chọn Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Kết nối ví và chọn mainnet</p></figcaption></figure>

### 2. Chọn chế độ NFT và điền thông tin

Chọn "NFT" ở mục "Chế độ token", trang sẽ chuyển sang các ô dành cho NFT. Tải ảnh NFT lên rồi điền thông tin sau:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-mode.png" alt=""><figcaption><p>Chọn chế độ NFT</p></figcaption></figure>

**Tên NFT**: tên của NFT, tối đa 32 ký tự.

**Ký hiệu NFT**: tên viết tắt của NFT, tối đa 10 ký tự.

**Mô tả NFT**: phần giới thiệu về NFT này.

### 3. Thêm thông tin liên hệ (không bắt buộc)

Muốn hiển thị link mạng xã hội của dự án thì bật công tắc "`Thêm thông tin liên hệ`" và điền những mục cần dùng.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-social.png" alt=""><figcaption><p>Thêm thông tin liên hệ</p></figcaption></figure>

**Website**: link trang chủ của dự án.

**Telegram**: link Telegram.

**Twitter**: link Twitter (X).

**Discord**: link Discord.

### 4. Thiết lập tùy chọn nâng cao (không bắt buộc)

Mở phần tùy chọn nâng cao, bạn quyết định có từ bỏ các quyền sau ngay khi tạo hay không:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-advanced.png" alt=""><figcaption><p>Thiết lập quyền</p></figcaption></figure>

* **Từ bỏ quyền cập nhật**: từ bỏ rồi thì không sửa được metadata của NFT nữa (tên, ký hiệu, ảnh...).
* **Từ bỏ quyền đóng băng**: từ bỏ rồi thì không đóng băng được token trong ví người nắm giữ nữa.
* **Từ bỏ quyền mint thêm**: từ bỏ rồi thì không mint thêm nguồn cung được nữa.

### 5. Nhấp "Confirm" để tạo NFT

Kiểm tra lại toàn bộ thông tin rồi nhấp nút "`Confirm`". Ví sẽ bật cửa sổ xác nhận giao dịch, nhấp "`Confirm`" trong ví để trả phí là hoàn tất.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-deploy.png" alt=""><figcaption><p>Xác nhận trong ví</p></figcaption></figure>

### 6. Xem thông tin NFT

Tạo thành công, trang sẽ hiển thị địa chỉ hợp đồng của NFT, có thể nhấp để sao chép.

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>Hiển thị địa chỉ hợp đồng</p></figcaption></figure>

Sau đó vào "`Quản lý token`", tìm NFT vừa tạo trong danh sách NFT để quản lý tiếp; cũng có thể nhập địa chỉ hợp đồng vào ô tìm kiếm ở phía trên trang để tra trực tiếp. Bạn cũng có thể tìm địa chỉ này trên trình duyệt khối Solana [https://solscan.io](https://solscan.io) để xem thông tin.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>Thông tin token trên trình duyệt khối</p></figcaption></figure>

## Kết quả và lưu ý

* Trang hiển thị địa chỉ hợp đồng, và tìm được NFT đó trong danh sách NFT ở "Quản lý token" hoặc trên Solscan là đã tạo xong.
* Đã từ bỏ quyền là không khôi phục được, hãy cân nhắc kỹ trước khi tạo.

## Câu hỏi thường gặp

### Q: Tạo NFT trên Solana có cần công khai source hợp đồng không?

**A:** Không. Token trên Solana chỉ là tài khoản được tạo ra từ hợp đồng chính thức đã phát hành, mọi token SPL đều dùng chung một hợp đồng.

### Q: Vì sao tạo xong ví lại hiện token không xác định hoặc không có ảnh?

**A:** Thông tin trong ví Phantom đôi khi bị chậm, phải mất một lúc mới hiện Logo và tên. Trước hết cứ tìm địa chỉ hợp đồng trên trình duyệt khối Solana để xem.

### Q: Tải ảnh lên có mất phí không?

**A:** Không. Nền tảng lưu trên IPFS, tải lên miễn phí.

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
