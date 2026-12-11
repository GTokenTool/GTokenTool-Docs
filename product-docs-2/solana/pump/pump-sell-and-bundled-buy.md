---
description: Dùng một ví để bán rồi dùng nhiều ví mua lại trong cùng một Jito Bundle.
---

# Bán và mua theo bó Pump

「Bán rồi mua lại」dùng một ví để bán token và dùng nhiều ví khác mua lại trong cùng một Jito Bundle; bán và mua hoàn tất trong cùng một block. Mỗi ví mua dùng tiền và số lượng của chính nó. Phí trên trang hiển thị **0.005 SOL**; phần phí trong biểu mẫu ghi: phí dịch vụ tính theo từng ví mua được tích chọn, **0.005 SOL** mỗi ví (hội viên 0.001 SOL), do **ví bán** trả một lần; tip ưu tiên mỗi vòng chỉ thu một lần và cũng do ví bán trả. Biểu mẫu trống không có ô chọn DEX.

## Chuẩn bị

1. Máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. Địa chỉ hợp đồng token; một ví bán đang giữ token đó; một hoặc nhiều ví mua có SOL.
3. Ví bán cần để đủ: tổng phí dịch vụ, tip ưu tiên của vòng này và phí mạng.
4. **Phí**: dưới cùng ghi 「phí 0.005 SOL」. Nguyên văn trong biểu mẫu: phí dịch vụ tính theo các ví mua được tích chọn, mỗi ví 0.005 SOL (hội viên 0.001 SOL), tổng do ví bán trả một lần; tip ưu tiên mỗi vòng chỉ thu một lần, do ví bán trả, không phụ thuộc số ví mua được tích; phí mạng trừ riêng từng giao dịch. Hướng dẫn còn ghi: phí dịch vụ 0.005 SOL × số địa chỉ mua (VIP 0.001), ví bán trả một lần. Các mức tip ưu tiên **0.0001 / 0.0003 / 0.0008** SOL.

## Các bước thao tác

### 1. Mở trang bán rồi mua lại

Mở: [https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)

Tiêu đề trang là 「Bán rồi mua lại」. Khi chưa kết nối, thao tác chính là **Connect**. Biểu mẫu trống không có ô chọn DEX.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="Toàn trang bán rồi mua lại khi chưa kết nối"><figcaption><p>Toàn trang khi chưa kết nối: địa chỉ token, ví bán, ví mua và tip tăng tốc; thao tác chính là Connect</p></figcaption></figure>

### 2. Nhập địa chỉ token

Trong 「01 Địa chỉ token」, điền theo gợi ý 「Chọn hoặc nhập địa chỉ token」.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="Ô địa chỉ token đang trống"><figcaption><p>Điền địa chỉ token cần bán rồi mua lại</p></figcaption></figure>

### 3. Không bắt buộc: mua về địa chỉ chỉ định

Nếu cần, bật hoặc điền 「Mua token về địa chỉ chỉ định (không bắt buộc)」. Không điền thì theo logic mặc định của trang, token mua vào từng ví mua.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="Ô mua về địa chỉ chỉ định, không bắt buộc"><figcaption><p>Ô 「Mua token về địa chỉ chỉ định (không bắt buộc)」</p></figcaption></figure>

### 4. Cấu hình ví bán

Trong 「Thiết lập ví bán」, điền 「Private key」của ví bán và 「Số lượng bán / TOKEN」(có thể dùng MAX). Khi trống, địa chỉ ví và số dư để trống.

{% hint style="warning" %}
Chỉ điền private key ở trang chính thức. Ví bán còn phải trả phí dịch vụ và tip ưu tiên của vòng này, hãy để dư SOL.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="Biểu mẫu ví bán đang trống"><figcaption><p>Private key và số lượng bán của ví bán; chưa điền thì số dư để trống</p></figcaption></figure>

### 5. Nhập ví mua

Trong 「02 Thiết lập ví mua」, nhấp 「Nhập ví」. Ngoài ra còn có 「Làm mới ví」, 「Xóa tất cả」, 「Chuyển khoản」, 「Thu gom」. Trạng thái trống gợi ý: chưa nhập ví nào, nhấp 「Nhập ví」 để thêm. Bảng gồm các cột tích chọn, địa chỉ, số dư SOL, số lượng mua...

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="Danh sách ví mua đang trống"><figcaption><p>Khi danh sách ví mua trống, nhấp 「Nhập ví」để thêm và điền số lượng mua</p></figcaption></figure>

### 6. Kiểm tra phí và tip tăng tốc

Phần phí trong biểu mẫu (nguyên văn):

* Phí dịch vụ: tính theo các ví mua được tích chọn, mỗi ví 0.005 SOL (hội viên 0.001 SOL), tổng do ví bán trả một lần.
* Tip ưu tiên: mỗi vòng chỉ thu một lần, do ví bán trả, không phụ thuộc số ví mua được tích.
* Phí mạng: trừ riêng cho từng giao dịch, ví nào gửi giao dịch đó thì ví đó trả.

Trong 「03 Tip tăng tốc」, chọn mức hoặc tự nhập. Khi chưa kết nối, thao tác chính là **Connect**; phí dưới cùng **0.005 SOL**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="Giải thích phí và tip tăng tốc"><figcaption><p>Đối chiếu giải thích phí dịch vụ và tip ưu tiên, chọn tip tăng tốc; chưa kết nối thì là Connect, phí 0.005 SOL</p></figcaption></figure>

## Kết quả và lưu ý

* Bán và mua được gửi trong cùng một Jito Bundle, cả bó cùng thành công hoặc cùng thất bại.
* Phí dịch vụ tính theo **ví mua được tích chọn** và do ví bán trả; hãy đảm bảo ví bán đủ SOL.
* Biểu mẫu trống không có ô chọn DEX.
* Bài này không đăng ảnh kết quả đã ký hay đã gửi.

## Câu hỏi thường gặp

### Q: Phí dịch vụ tính theo ai và ai trả?

**A:** Theo các ví mua được tích chọn, mỗi ví 0.005 SOL (hội viên 0.001), do ví bán trả một lần; tip ưu tiên mỗi vòng một lần, cũng do ví bán trả. Hướng dẫn ghi 「0.005 SOL × số địa chỉ mua (VIP 0.001), ví bán trả một lần」.

### Q: Biểu mẫu trống có ô chọn DEX không?

**A:** Không.

### Q: 「Mua token về địa chỉ chỉ định」có bắt buộc không?

**A:** Không, mục này được ghi là không bắt buộc.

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
