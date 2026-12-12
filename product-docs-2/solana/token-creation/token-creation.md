---
description: Tạo token SPL trên Solana một cú nhấp, không cần viết code; hỗ trợ tạo địa chỉ hợp đồng vanity.
---

# Tạo token Solana một cú nhấp (tạo được địa chỉ vanity)

Công cụ tạo token một cú nhấp của GTokenTool biến việc tạo token SPL thành một biểu mẫu trực quan: điền tên, ký hiệu, độ chính xác, tổng cung và tải Logo lên, xác nhận là token đã lên Solana, không cần viết code. Công cụ còn hỗ trợ tạo địa chỉ hợp đồng "vanity", và ngay khi tạo có thể chọn từ bỏ quyền cập nhật, đóng băng hay mint thêm.

Bài này nói về token SPL chuẩn. Cần token có phí giao dịch thì xem [Tạo token phí giao dịch SPL Token 2022](token-2022-creation.md).

## Video hướng dẫn

{% embed url="https://youtu.be/lWb8YsgsTTA?si=t8B6hd5b8YZ32Qix" %}

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Phí dịch vụ nền tảng là 0.05 SOL. Cộng thêm tiền thuê tài khoản, phí mạng và các khoản linh tinh khác, ví thực tế cần chuẩn bị nhiều hơn 0.05 SOL, có thể khoảng 0.07 SOL hoặc hơn; con số cụ thể lấy theo hiển thị trước khi gửi trên trang.
3. Chuẩn bị phần mềm vượt tường lửa (VPN/accelerator) để mạng ổn định.
4. Logo token và thông tin liên quan (tên, ký hiệu, tổng cung, mô tả, link mạng xã hội...).
5. Tạo token trên điện thoại thì dùng ví Phantom hoặc ví Web3 của OKX, đừng dùng ví TP: ví TP không tải Logo lên được.

## Các bước thao tác

### 1. Kết nối ví Phantom

Mở trang tạo token: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Nhấp "Kết nối ví", xác nhận kết nối trong ví, rồi chọn nút mạng **Main** (mainnet). Kết nối xong, góc phải trên trang sẽ hiện địa chỉ ví của bạn. Ảnh dưới minh họa bằng testnet; tạo token thật thì chọn Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Kết nối ví</p></figcaption></figure>

### 2. Chọn chế độ tạo token, điền thông tin và tải Logo

Trước tiên chọn chế độ ở mục "Chế độ token" (bài này tạo token SPL chuẩn nên chọn "Token chuẩn"), rồi điền thông tin token theo hướng dẫn dưới đây:

<figure><img src="../../.gitbook/assets/en-soltokb-spl-details.png" alt=""><figcaption><p>Điền thông tin token</p></figcaption></figure>

**Tên đầy đủ**: tên của token (ví dụ GTokenTool), nhận tiếng Anh, tiếng Trung hoặc trộn cả hai, tối đa 32 ký tự.

**Ký hiệu**: tên viết tắt của token, tức symbol (ví dụ GTT), nhận tiếng Anh, tiếng Trung hoặc trộn cả hai, tối đa 10 ký tự.

**Độ chính xác**: quyết định token chia nhỏ được đến đơn vị nào. Token SPL có độ chính xác tối đa là 9; thường dùng 6 (token tiện ích) và 9 (ứng dụng cần độ chính xác cao), còn 0 thường dành cho NFT. Tham khảo bảng dưới đây:

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>Tham khảo thông số độ chính xác</p></figcaption></figure>

**Tổng cung**: tổng lượng token phát hành, mức trần phụ thuộc độ chính xác: độ chính xác 9 thì không quá 10 tỷ, độ chính xác 8 thì không quá 100 tỷ, cứ thế giảm dần.

**Mô tả (không bắt buộc)**: phần giới thiệu về token.

**Logo**: ảnh đại diện của token, hiển thị trong ví và nhiều nơi khác; ảnh không quá 2M.

### 3. Thêm thông tin liên hệ (không bắt buộc)

Muốn hiển thị link mạng xã hội của dự án thì bật công tắc "`Thêm thông tin liên hệ`" và điền những mục cần dùng, mục nào không cần thì để trống.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Thêm thông tin liên hệ</p></figcaption></figure>

**Website**: link trang chủ của dự án.

**Telegram**: link Telegram.

**Twitter**: link Twitter (X).

**Discord**: link Discord.

### 4. Thiết lập tùy chọn nâng cao (không bắt buộc)

**Hợp đồng vanity**: muốn địa chỉ hợp đồng token có dạng dễ nhớ thì dùng tính năng hợp đồng vanity để tạo địa chỉ, rồi dùng địa chỉ đó tạo token.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Tạo hợp đồng vanity</p></figcaption></figure>

**Thiết lập quyền**: tại đây quyết định có từ bỏ quyền cập nhật, đóng băng, mint thêm ngay khi tạo hay không, và có mint token sang địa chỉ khác hay không.

* **Từ bỏ quyền cập nhật**: từ bỏ rồi thì không sửa được metadata của token nữa (tên, ký hiệu, Logo...).
* **Từ bỏ quyền đóng băng**: từ bỏ rồi thì không đóng băng được token trong ví người nắm giữ nữa.
* **Từ bỏ quyền mint thêm**: từ bỏ rồi thì không mint thêm token mới được, tổng cung cố định từ đó. Từ bỏ quyền mint thêm thường khiến nhà đầu tư yên tâm hơn.
* **Mint sang địa chỉ chỉ định**: token sẽ được mint vào địa chỉ bạn điền, không phải ví dùng để tạo token.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Thiết lập nâng cao</p></figcaption></figure>

{% hint style="warning" %}
Từ bỏ quyền là không thể hoàn tác. Nếu sau này định thêm thanh khoản trên Raydium thì phải từ bỏ quyền đóng băng và quyền mint (mint thêm); quyền cập nhật thì tùy bạn, nhưng từ bỏ rồi là không sửa được metadata nữa.
{% endhint %}

### 5. Nhấp "Confirm" để tạo token

Kiểm tra lại toàn bộ thông tin rồi nhấp nút "`Confirm`". Ví sẽ bật cửa sổ xác nhận giao dịch, nhấp "`Confirm`" trong ví để trả phí là hoàn tất.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-deploy.png" alt=""><figcaption><p>Xác nhận trong ví</p></figcaption></figure>

### 6. Xem thông tin token

Tạo thành công, trang sẽ bật hộp thông báo kèm địa chỉ token, hãy sao chép và lưu lại. Bạn cũng có thể tìm địa chỉ này trên trình duyệt khối Solana [https://solscan.io](https://solscan.io) để xem thông tin token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>Thông tin token trên trình duyệt khối</p></figcaption></figure>

## Kết quả và lưu ý

* Trang bật ra địa chỉ token và tìm được token đó trên Solscan là đã tạo xong. Sau đó có thể tạo bể thanh khoản để token giao dịch được.
* Ví tạm thời hiện "token không xác định" hoặc chưa có Logo là chuyện bình thường, thường do ví cập nhật thông tin chậm; xem câu hỏi thường gặp bên dưới.
* Đã từ bỏ quyền cập nhật, đóng băng hay mint thêm thì không khôi phục được. Còn cần mint thêm thì giữ lại quyền mint khi tạo.

## Câu hỏi thường gặp

### Q: Tạo token trên Solana có cần công khai source hợp đồng không?

**A:** Không. Token trên Solana chỉ là tài khoản được tạo ra từ hợp đồng chính thức đã phát hành, mọi token SPL đều dùng chung một hợp đồng.

### Q: Vì sao tạo token xong ví lại hiện token không xác định hoặc không có Logo?

**A:** Thông tin trong ví Phantom đôi khi bị chậm, phải mất một lúc mới hiện Logo và tên token. Trước hết cứ tìm địa chỉ token trên trình duyệt khối Solana để xem.

### Q: Khi nào cần từ bỏ quyền?

**A:** Token định thêm thanh khoản trên Raydium thì phải từ bỏ quyền đóng băng và quyền mint (mint thêm). Quyền sửa metadata thì tự chọn có từ bỏ hay không; từ bỏ rồi là không sửa metadata được nữa.

### Q: Tải Logo lên có mất phí không?

**A:** Không. Nền tảng lưu trên IPFS, tải lên miễn phí.

### Q: Logo token biến mất thì làm sao?

**A:** Có thể token chưa đáp ứng yêu cầu hiển thị của ví. Muốn người dùng thấy Logo, token cần được niêm yết trên CoinGecko hoặc Birdeye.so. Ví Phantom vì lý do hiệu năng và tài nguyên nên không hiển thị Logo cho mọi token, nhất là token mới, TVL thấp hoặc vốn hóa thấp.

### Q: Ký hiệu token là gì?

**A:** Ký hiệu là dấu nhận diện ngắn của token, thường là vài chữ in hoa như SOL hay USDC, tương ứng với mục "Ký hiệu" trên trang tạo token.

### Q: Độ chính xác của token là gì, điền thế nào?

**A:** Độ chính xác quy định token chia nhỏ được đến đơn vị nào. Token SPL có độ chính xác tối đa là 9, thường dùng 6 (token tiện ích) và 9 (ứng dụng cần độ chính xác cao), còn 0 thường dành cho NFT.

### Q: Vì sao phải từ bỏ quyền sửa metadata?

**A:** Từ bỏ rồi thì các thuộc tính cơ bản của token (tên, ký hiệu, hình ảnh...) không đổi được nữa. Việc này thường dùng để tăng tính minh bạch, cho thấy dự án sẽ không sửa thông tin token nữa.

### Q: Từ bỏ quyền đóng băng nghĩa là gì?

**A:** Từ bỏ quyền đóng băng rồi thì người tạo không đóng băng hay mở đóng băng token của bất kỳ ai được nữa, người dùng cũng tin token hơn.

### Q: Từ bỏ quyền mint nghĩa là gì?

**A:** Từ bỏ quyền mint rồi thì phát hành xong là không mint thêm được, nguồn cung cố định, tránh được lạm phát.

### Q: Làm sao đảm bảo token tôi tạo được an toàn?

**A:** Công cụ tạo token của GTokenTool tuân theo các thực hành bảo mật chuẩn của mạng Solana. Giữ kỹ private key và không chia sẻ cho bên thứ ba không đáng tin là yếu tố then chốt để token an toàn.

### Q: Tạo token mất bao lâu?

**A:** Thường chỉ vài phút. Gửi đủ thông tin và trả phí xong là token gần như có hiệu lực ngay trên mạng Solana.

### Q: Có mint thêm token SPL trên Solana được không?

**A:** Được, với điều kiện lúc tạo đã giữ lại quyền mint thêm. Đã từ bỏ quyền này thì không mint thêm được nữa.

### Q: Phí Gas không đủ thì làm sao?

**A:** Phí dịch vụ nền tảng là 0.05 SOL. Tạo token và các tài khoản liên quan còn phải trả tiền thuê tài khoản, phí mạng và khoản linh tinh, tổng có thể khoảng 0.13 SOL, hãy đảm bảo ví đủ số dư. Đây không phải mức giá cố định, con số cụ thể lấy theo hiển thị trước khi gửi trên trang.

### Q: Token không chuyển được thì làm sao?

**A:** Bên nhận cần tạo Token Account liên kết trước (có thể tạo bằng `spl-token create-account`).

### Q: Lỡ từ bỏ quyền rồi thì sao?

**A:** Quyền đã từ bỏ là không khôi phục được. Ví dụ lỡ đốt quyền mint (mint authority) thì không mint thêm token được nữa, nên hãy tính trước khi thao tác.

### Q: Muốn hiển thị biểu tượng và thông tin trên CoinMarketCap thì phải làm gì?

**A:** Cần tải metadata token lên qua Metaplex.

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
