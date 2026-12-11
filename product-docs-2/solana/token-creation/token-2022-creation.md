---
description: Tạo token Token-2022 có phí giao dịch mà không cần viết code; tùy chỉnh mức phí, mức phí tối đa và địa chỉ rút phí.
---

# Tạo token phí giao dịch SPL Token 2022

Token-2022 là chuẩn token mới của Solana. Khác với token SPL thường, nó cho phép đặt "phí giao dịch" ngay ở tầng hợp đồng: mỗi lần chuyển token, một phần phí sẽ tự động bị trừ theo mức bạn đặt, sau đó địa chỉ rút phí thu về, dùng cho chia thưởng dự án, mua lại hay marketing... GTokenTool biến các cấu hình này thành biểu mẫu trực quan, không cần viết code.

Chỉ cần token thường, không có phí, thì xem [Tạo token Solana một cú nhấp](token-creation.md); cách rút phí xem [Rút thuế SPL Token 2022](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).

## Video hướng dẫn

{% embed url="https://youtu.be/_uG2YfnkbbM?si=LS8sMWPd410f9K1-" %}

## Chuẩn bị

1. Một máy tính hoặc điện thoại.
2. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Phí dịch vụ nền tảng là 0.05 SOL. Cộng thêm tiền thuê tài khoản, phí mạng và các khoản linh tinh, ví thực tế cần chuẩn bị nhiều hơn 0.05 SOL, có thể khoảng 0.07 SOL; con số cụ thể lấy theo hiển thị trước khi gửi trên trang.
4. Chuẩn bị phần mềm vượt tường lửa (VPN/accelerator) để mạng ổn định.

## Các bước thao tác

### 1. Kết nối ví Phantom

Mở trang tạo token: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Nhấp "Kết nối ví", xác nhận kết nối trong ví, rồi chọn nút mạng **Main** (mainnet). Ảnh dưới minh họa bằng testnet; tạo token thật thì chọn Main.

<figure><img src="../../.gitbook/assets/en-soltok-connect-modal.png" alt=""><figcaption><p>Chọn ví và kết nối mainnet</p></figcaption></figure>

### 2. Chọn chế độ token, điền thông tin và thiết lập phí

Trước tiên chọn "Token phí giao dịch" ở mục "Chế độ token", rồi điền thông tin cơ bản:

<figure><img src="../../.gitbook/assets/en-soltok-fee-basic-info.png" alt=""><figcaption><p>Điền thông tin token</p></figcaption></figure>

**Tên token**: tên token (ví dụ GTOKENTOOL), nhận tiếng Anh, tiếng Trung hoặc trộn cả hai, tối đa 32 ký tự.

**Ký hiệu**: tên viết tắt của token (ví dụ GTOKEN), nhận tiếng Anh, tiếng Trung hoặc trộn cả hai, tối đa 10 ký tự.

**Độ chính xác**: số chữ số thập phân của token, mặc định 9. Độ chính xác quyết định mức trần tổng cung.

**Tổng cung**: tổng lượng token phát hành. Độ chính xác 9 thì không quá 10 tỷ, độ chính xác 8 thì không quá 100 tỷ, cứ thế giảm dần.

<figure><img src="../../.gitbook/assets/image (500).png" alt=""><figcaption><p>Tham khảo thông số</p></figcaption></figure>

**Mô tả (không bắt buộc)**: phần giới thiệu về token.

**Logo**: ảnh đại diện của token, hiển thị trong ví và nhiều nơi khác; ảnh không quá 2M.

Tiếp theo điền phần thiết lập phí:

<figure><img src="../../.gitbook/assets/en-soltok-fee-rate.png" alt=""><figcaption><p>Thiết lập mức phí chuyển</p></figcaption></figure>

**Mức phí chuyển**: tỷ lệ phí thu trên mỗi giao dịch hoặc lần chuyển, tính theo phần trăm.

**Phí tối đa**: mức trần phí thu cho một lần chuyển hoặc giao dịch. Để trống thì mặc định bằng tổng cung.

**Địa chỉ sở hữu**: địa chỉ nắm toàn bộ quyền của token, mặc định là địa chỉ ví đang kết nối.

**Địa chỉ ví rút phí**: địa chỉ có quyền rút phần phí mà token tạo ra, mặc định là địa chỉ ví đang kết nối.

### 3. Thêm thông tin liên hệ (không bắt buộc)

Muốn hiển thị link mạng xã hội của dự án thì bật công tắc "`Thêm thông tin liên hệ`" và điền những mục cần dùng.

<figure><img src="../../.gitbook/assets/en-soltok-fee-rate-off.png" alt=""><figcaption><p>Thêm thông tin liên hệ</p></figcaption></figure>

**Website**: link trang chủ của dự án.

**Telegram**: link Telegram.

**Twitter**: link Twitter (X).

**Discord**: link Discord.

### 4. Thiết lập nâng cao (không bắt buộc)

{% hint style="warning" %}
Chưa hiểu rõ các tính năng nâng cao dưới đây thì đừng điền hay sửa, cứ để mặc định.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltok-fee-advanced-settings.png" alt=""><figcaption><p>Thiết lập nâng cao</p></figcaption></figure>

**Ủy quyền quyền token**: giao quyền của token cho một địa chỉ khác; địa chỉ đó có thể đốt hoặc chuyển bất kỳ lượng token nào.

**Lãi suất % (0.00 - 100)**: đặt lãi suất cho token, mô phỏng trái phiếu và các tài sản thực tế khác, nắm giữ là được hưởng lãi. Phải thiết lập mức phí giao dịch trước.

**Không chuyển được (token soulbound)**: mặc định tắt. Bật lên thì token không chuyển được sang địa chỉ khác, thường dùng cho dự án kiểu chứng nhận thành tích.

### 5. Tùy chọn nâng cao: hợp đồng vanity và thiết lập quyền (không bắt buộc)

**Hợp đồng vanity**: muốn địa chỉ hợp đồng token có dạng dễ nhớ thì dùng tính năng hợp đồng vanity để tạo địa chỉ, rồi dùng địa chỉ đó tạo token.

<figure><img src="../../.gitbook/assets/en-soltok-vanity-panel.png" alt=""><figcaption><p>Tạo hợp đồng vanity</p></figcaption></figure>

**Thiết lập quyền**: quyết định có từ bỏ các quyền sau ngay khi tạo hay không:

* **Từ bỏ quyền cập nhật**: từ bỏ rồi thì không sửa được metadata của token nữa (tên, ký hiệu, Logo...).
* **Từ bỏ quyền đóng băng**: từ bỏ rồi thì không đóng băng được token trong ví người nắm giữ nữa.
* **Từ bỏ quyền mint thêm**: từ bỏ rồi thì không mint thêm token mới được, tổng cung cố định từ đó. Từ bỏ quyền mint thêm thường khiến nhà đầu tư yên tâm hơn.

<figure><img src="../../.gitbook/assets/en-soltok-fee-authority.png" alt=""><figcaption><p>Thiết lập quyền</p></figcaption></figure>

### 6. Nhấp "Xác nhận" để tạo token

Kiểm tra lại toàn bộ thông tin rồi nhấp nút "`Xác nhận`". Ví sẽ bật cửa sổ xác nhận giao dịch, nhấp "`Confirm`" trong ví để trả phí là hoàn tất.

<figure><img src="../../.gitbook/assets/image (373).png" alt=""><figcaption><p>Xác nhận trong ví</p></figcaption></figure>

### 7. Xem token

Tạo thành công, trang sẽ bật hộp thông báo hiển thị địa chỉ token và mã giao dịch, hãy sao chép và lưu lại.

<figure><img src="../../.gitbook/assets/image (375).png" alt=""><figcaption><p>Hiển thị địa chỉ hợp đồng và mã giao dịch</p></figcaption></figure>

Bạn cũng có thể tìm địa chỉ này trên trình duyệt khối Solana [https://solscan.io](https://solscan.io) để xem thông tin token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-02-03.png" alt=""><figcaption><p>Thông tin token trên trình duyệt khối</p></figcaption></figure>

## Kết quả và lưu ý

* Trang bật ra địa chỉ token và tìm được token đó trên Solscan là đã tạo xong.
* Phí sinh ra từ giao dịch không tự về tài khoản, phải do địa chỉ ví rút phí rút về; cách làm xem [Rút thuế SPL Token 2022](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).
* Đã từ bỏ quyền cập nhật, đóng băng hay mint thêm thì không khôi phục được, hãy cân nhắc kỹ trước khi tạo.
* Có chỗ nào chưa rõ, hãy vào nhóm Telegram chính thức: [https://t.me/gtokentool](https://t.me/gtokentool)

## Câu hỏi thường gặp

### Q: Tạo token trên Solana có cần công khai source hợp đồng không?

**A:** Không. Token trên Solana chỉ là tài khoản được tạo ra từ hợp đồng chính thức đã phát hành, mọi token SPL đều dùng chung một hợp đồng.

### Q: Vì sao tạo token xong ví lại hiện token không xác định hoặc không có Logo?

**A:** Thông tin trong ví Phantom đôi khi bị chậm, phải mất một lúc mới hiện Logo và tên token. Trước hết cứ tìm địa chỉ token trên trình duyệt khối Solana để xem.

### Q: Tải Logo lên có mất phí không?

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
