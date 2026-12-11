---
description: "Tạo token chia thưởng người nắm giữ trên nền Token-2022: thu phí chuyển theo mức đặt sẵn và chia lại cho người nắm giữ."
hidden: true
---

# Tạo token chia thưởng người nắm giữ Solana

Token chia thưởng dựa trên chuẩn Token-2022: đặt mức phí chuyển khi tạo, sau đó mỗi lần chuyển, phần phí thu được sẽ được hệ thống tự động chia theo tỷ lệ cho những người nắm giữ — giao dịch là có thưởng. Toàn bộ quá trình làm trên giao diện trực quan, không cần viết hợp đồng thông minh.

Chỉ cần thu phí rồi tự rút, thì xem [Tạo token phí giao dịch SPL Token 2022](token-2022-creation.md).

## Video hướng dẫn

{% embed url="https://youtu.be/VOwUVTgkgu8?si=HKuPSJwaLkg08YdT" %}

## Chuẩn bị

1. Một máy tính hoặc điện thoại.
2. Ví Solana, ví dụ Phantom ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Phí dịch vụ nền tảng là 0.05 SOL. Cộng thêm tiền thuê tài khoản, phí mạng và các khoản linh tinh, ví thực tế cần chuẩn bị nhiều hơn 0.05 SOL; con số cụ thể lấy theo hiển thị trước khi gửi trên trang.
4. Chuẩn bị phần mềm vượt tường lửa (VPN/accelerator) để kết nối mainnet Solana ổn định.

## Các bước thao tác

### 1. Kết nối ví Phantom

Mở trang tạo token: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Nhấp "Kết nối ví", xác nhận kết nối trong ví, rồi chọn nút mạng **Main** (mainnet). Ảnh dưới minh họa bằng testnet; tạo token thật thì chọn Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-20-20.png" alt=""><figcaption><p>Kết nối ví và chọn mạng</p></figcaption></figure>

### 2. Chọn chế độ token, điền thông tin và thiết lập phí

Trước tiên chọn "Chia thưởng người nắm giữ" ở mục "Chế độ token", rồi điền thông tin cơ bản:

{% hint style="warning" %}
Chọn "Chia thưởng người nắm giữ" xong, trang sẽ cảnh báo: loại token này chỉ hỗ trợ sàn Raydium V3, các DApp khác đều không hỗ trợ, hãy dùng thận trọng.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-13-14.png" alt=""><figcaption><p>Điền thông tin cơ bản của token</p></figcaption></figure>

**Tên token**: tên token (ví dụ GTOKEN), nhận tiếng Anh, tiếng Trung hoặc trộn cả hai, tối đa 32 ký tự.

**Ký hiệu**: tên viết tắt của token (ví dụ G), nhận tiếng Anh, tiếng Trung hoặc trộn cả hai, tối đa 10 ký tự.

**Độ chính xác**: số chữ số thập phân của token, mặc định 9. Độ chính xác quyết định mức trần tổng cung.

**Tổng cung**: tổng lượng token phát hành. Độ chính xác 9 thì không quá 10 tỷ, độ chính xác 8 thì không quá 100 tỷ, cứ thế giảm dần.

**Mô tả (không bắt buộc)**: phần giới thiệu về token.

**Logo**: ảnh đại diện của token, hiển thị trong ví và nhiều nơi khác; ảnh không quá 2M.

Tiếp theo điền phần thiết lập phí:

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-18-30.png" alt=""><figcaption><p>Thiết lập mức phí chuyển</p></figcaption></figure>

**Mức phí chuyển**: tỷ lệ phí thu trên mỗi giao dịch hoặc lần chuyển, tính theo phần trăm.

**Phí tối đa**: mức trần phí thu cho một lần chuyển hoặc giao dịch.

**Địa chỉ ví quyền**: địa chỉ nắm toàn bộ quyền của token, mặc định là địa chỉ ví đang kết nối.

### 3. Thêm thông tin liên hệ (không bắt buộc)

Muốn hiển thị link mạng xã hội của dự án thì bật công tắc "`Thêm thông tin liên hệ`" và điền những mục cần dùng.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-23-45.png" alt=""><figcaption><p>Thêm thông tin liên hệ</p></figcaption></figure>

**Website**: link trang chủ của dự án.

**Telegram**: link Telegram.

**Twitter**: link Twitter (X).

**Discord**: link Discord.

### 4. Thiết lập nâng cao (không bắt buộc)

{% hint style="warning" %}
Chưa hiểu rõ các tính năng nâng cao dưới đây thì đừng điền hay sửa, cứ để mặc định.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-19-34.png" alt=""><figcaption><p>Thiết lập nâng cao</p></figcaption></figure>

**Ủy quyền quyền token**: giao quyền của token cho một địa chỉ khác; địa chỉ đó có thể đốt hoặc chuyển bất kỳ lượng token nào.

**Lãi suất % (0.00 - 100)**: đặt lãi suất cho token, mô phỏng trái phiếu và các tài sản thực tế khác, nắm giữ là được hưởng lãi. Phải thiết lập mức phí giao dịch trước.

**Không chuyển được (token soulbound)**: mặc định tắt. Bật lên thì token không chuyển được sang địa chỉ khác, thường dùng cho dự án kiểu chứng nhận thành tích.

### 5. Tùy chọn nâng cao: hợp đồng vanity và thiết lập quyền (không bắt buộc)

**Hợp đồng vanity**: muốn địa chỉ hợp đồng token có dạng dễ nhớ thì dùng tính năng hợp đồng vanity để tạo địa chỉ, rồi dùng địa chỉ đó tạo token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-24-43.png" alt=""><figcaption><p>Tạo hợp đồng vanity</p></figcaption></figure>

**Thiết lập quyền**: quyết định có từ bỏ các quyền sau ngay khi tạo hay không:

* **Từ bỏ quyền cập nhật**: từ bỏ rồi thì không sửa được metadata của token nữa (tên, ký hiệu, Logo...).
* **Từ bỏ quyền đóng băng**: từ bỏ rồi thì không đóng băng được token trong ví người nắm giữ nữa.
* **Từ bỏ quyền mint thêm**: từ bỏ rồi thì không mint thêm token mới được, tổng cung cố định từ đó. Từ bỏ quyền mint thêm thường khiến nhà đầu tư yên tâm hơn.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_10-49-34.png" alt=""><figcaption><p>Thiết lập quyền</p></figcaption></figure>

### 6. Nhấp "Confirm" để tạo token

Kiểm tra lại toàn bộ thông tin rồi nhấp nút "`Confirm`". Ví sẽ bật cửa sổ xác nhận giao dịch, nhấp "`Confirm`" trong ví để trả phí là hoàn tất.

<figure><img src="../../.gitbook/assets/Snipaste_2026-04-20_11-32-57.png" alt=""><figcaption><p>Xác nhận trong ví</p></figcaption></figure>

### 7. Xem token

Tạo thành công, trang sẽ bật cửa sổ "Địa chỉ ví rút phí" trước, sau đó mới hiện địa chỉ token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-23-58.png" alt=""><figcaption><p>Hiển thị private key của ví rút phí</p></figcaption></figure>

{% hint style="danger" %}
Cửa sổ "Địa chỉ ví rút phí" hiển thị private key của ví rút phí, và chỉ hiện đúng một lần. Hãy sao chép và lưu cẩn thận, không gửi cho bất kỳ ai; lưu xong mới nhấp "Xác nhận" để đóng cửa sổ.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-24-18.png" alt=""><figcaption><p>Hiển thị địa chỉ hợp đồng token</p></figcaption></figure>

Sau đó vào "`Quản lý token`", tìm token vừa tạo trong danh sách token chia thưởng để quản lý tiếp; cũng có thể nhập địa chỉ token vào ô tìm kiếm ở phía trên trang để tra trực tiếp.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-25-59.png" alt=""><figcaption><p>Danh sách token</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-26-27.png" alt=""><figcaption><p>Kết quả tra cứu token</p></figcaption></figure>

Bạn cũng có thể tìm địa chỉ token trên trình duyệt khối Solana [https://solscan.io](https://solscan.io) để xem thông tin.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-32-03.png" alt=""><figcaption><p>Thông tin token trên trình duyệt khối</p></figcaption></figure>

## Kết quả và lưu ý

* Cửa sổ bật ra địa chỉ token, và tìm được token đó trong danh sách token chia thưởng ở "Quản lý token" hoặc trên Solscan là đã tạo xong.
* Private key của ví rút phí chỉ hiện một lần, hãy lưu lại trước khi đóng cửa sổ.
* Token chia thưởng chỉ hỗ trợ sàn Raydium V3, các DApp khác đều không hỗ trợ.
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
