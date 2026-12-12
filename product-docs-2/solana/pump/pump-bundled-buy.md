---
description: Dùng nhiều ví nhập để mua token pump.fun trong cùng một Jito Bundle.
---

# Mua Pump một cú nhấp

“Nhập ví mua hàng loạt”cho phép nhiều ví cùng mua qua router trong một Jito Bundle. Phần giới thiệu trên trang ghi rõ: Pump bonding curve và PumpSwap tối đa khoảng **10** ví, Raydium khoảng **15** ví; phí dịch vụ **0.005 SOL/ví** (hội viên 0.001 SOL), cùng tip Jito do **ví nhập đầu tiên** trả; trượt giá cố định 100%.

## Video hướng dẫn

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)), mạng là **Solana Mainnet**.
2. Địa chỉ token cần mua và các ví nhập dùng để mua.
3. Mỗi ví chừa theo hướng dẫn trên trang: số tiền mua trên dòng × 1.01, cộng thêm khoảng 0.007 SOL Gas; ví nhập đầu tiên còn phải gánh tổng phí dịch vụ và tip Jito.
4. **Phí (lấy theo hiển thị hiện tại trên trang)**: phí hiển thị **0.005 SOL**; các mức tip ưu tiên mặc định **0.0001** / nhanh **0.0003** / cực nhanh **0.0008** SOL.

## Các bước thao tác

### 1. Mở trang nhập ví mua hàng loạt

Mở: [https://sol.gtokentool.com/zh-CN/pump/pumpBuy](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)

Tiêu đề trang là “Nhập ví mua hàng loạt”. Nhấp **Connect** để kết nối ví.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-01-full.png" alt="Toàn trang nhập ví mua hàng loạt khi chưa kết nối"><figcaption><p>Toàn trang khi chưa kết nối: token cần mua, danh sách ví và tip tăng tốc</p></figcaption></figure>

### 2. Điền token cần mua

Trong “01 Token cần mua”, điền hoặc chọn token theo gợi ý “Chọn hoặc nhập địa chỉ token”.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-02-token.png" alt="Ô token cần mua đang trống"><figcaption><p>Chọn hoặc nhập địa chỉ token cần mua</p></figcaption></figure>

### 3. (Không bắt buộc) Mua về địa chỉ chỉ định

Ô “Mua token về địa chỉ chỉ định (không bắt buộc)”có ghi chú: TOKEN mua được sẽ về địa chỉ chỉ định, không điền thì mua vào tài khoản tương ứng. Có thể dùng nút “Ví hiện tại”theo gợi ý trên trang.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-03-recv-optional.png" alt="Ô mua về địa chỉ chỉ định, không bắt buộc"><figcaption><p>Có thể điền địa chỉ nhận; không điền thì mua vào đúng tài khoản nhập tương ứng</p></figcaption></figure>

### 4. Nhập ví và điền số lượng mua

Trong “02 Danh sách ví”, nhấp “Nhập ví”. Trạng thái trống gợi ý: chưa nhập ví nào, nhấp “Nhập ví” để thêm. Các cột của bảng gồm: #, địa chỉ, số dư SOL, số lượng mua, thao tác. Khu tổng hợp hiển thị số địa chỉ, số dư SOL và tổng số lượng mua.

{% hint style="warning" %}
Private key chỉ dùng để ký tại máy bạn. Đừng gửi private key cho người khác. Nhập xong có thể dùng “Làm mới ví” để đối chiếu số dư rồi mới điền số lượng mua từng dòng.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-04-wallets-empty.png" alt="Danh sách ví mua hàng loạt đang trống"><figcaption><p>Nhập ví xong thì điền số lượng mua từng dòng; chưa nhập thì danh sách trống</p></figcaption></figure>

### 5. Đặt tip ưu tiên và gửi

Trong “03 Tip tăng tốc”, chọn mặc định / nhanh / cực nhanh hoặc tự nhập mức tip. Khi chưa kết nối, nút là **Connect**; kết nối và kiểm tra tổng số lượng mua xong, bấm nút trên trang để gửi và xác nhận trong ví. Theo hướng dẫn, bundle không lên chuỗi thì không phát sinh phí dịch vụ và tip (bài này không đăng ảnh hash thành công).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-05-tip-fee.png" alt="Tip tăng tốc và phí 0.005 SOL"><figcaption><p>Chọn mức tip ưu tiên; phí hiển thị là 0.005 SOL</p></figcaption></figure>

## Kết quả và lưu ý

* Mọi lệnh mua được gửi cùng nhau trong một Jito Bundle: tất cả cùng thành công hoặc cùng thất bại.
* Ví nhập đầu tiên phải gánh phí dịch vụ × số ví, tip Jito, và cả tiền thuê tài khoản token nếu bạn điền địa chỉ nhận.
* Số tiền mua của các ví có thể khác nhau; còn dòng trống thì thường không gửi được.
* Trang tự nhận biết token còn trên đường cong liên kết hay đã sang PumpSwap; token đang trong quá trình di chuyển có thể không mua được.

## Câu hỏi thường gặp

### Q: Mỗi ví cần chuẩn bị bao nhiêu SOL?

**A:** Hướng dẫn trên trang ghi: ít nhất số tiền trên dòng × 1.01 rồi cộng thêm 0.007 SOL Gas. Ví nhập đầu tiên còn phải trả phí dịch vụ và tip Jito.

### Q: Số tiền mua của các ví có phải giống nhau không?

**A:** Không cần. Mỗi địa chỉ nhập có ô số lượng mua riêng.

### Q: Tối đa bao nhiêu ví?

**A:** Phần giới thiệu và hướng dẫn ghi: Pump bonding curve và PumpSwap 10 ví; Raydium 15 ví. Hãy theo giải thích hiện tại trên trang.

### Q: Bundle thất bại có bị trừ phí dịch vụ và tip không?

**A:** Theo giải thích trên trang, phí dịch vụ và tip đều nằm trong giao dịch đóng gói, bundle không lên chuỗi thì không bị trừ; chỉ những giao dịch thật sự lên chuỗi mới trả phí mạng của mình.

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
