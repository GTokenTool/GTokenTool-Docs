---
description: "Bán mọi token được chọn trong ví thành SOL bằng một cú nhấp; phí dịch vụ 1% trên SOL nhận được."
---

# Bán toàn bộ token một cú nhấp

Công cụ **bán toàn bộ một cú nhấp** của GTokenTool quét tài sản trong ví, tích chọn rồi bán token thành SOL. Hỗ trợ hai nguồn là **ví** (đang kết nối) và **khóa riêng**, đồng thời có thể dùng “Tự tích ≥ $”để tích hàng loạt theo giá trị USD.

Phí dịch vụ nền tảng: thu **1%** trên SOL nhận được của mỗi lệnh khớp, trừ luôn trong giao dịch; **hoán đổi thất bại không thu phí**. SOL gốc vẫn ở nguyên trong ví; hỗ trợ SPL và Token-2022. Bán hết **không** tự đóng tài khoản token rỗng (mỗi tài khoản khoảng 0.00204 SOL rent, cần [thu hồi rent](rent-withdrawal.md) riêng).

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), hoặc khóa riêng của ví cần bán hết.
2. Ví còn đủ SOL trả phí mạng và phí dịch vụ.
3. Chắc chắn token cần bán có thanh khoản; không có thanh khoản có thể hoán đổi thất bại.
4. Chọn mạng **Solana Mainnet**. Ảnh demo có thể hiện “Connect”khi chưa kết nối thật; khi thao tác hãy kết nối và chọn mainnet.

## Các bước thao tác

### 1. Mở trang và chọn nguồn

Mở trang: [https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)

Mặc định ở chế độ “Ví”: kết nối ví hiện tại rồi bấm “Làm mới danh sách”.

<figure><img src="../../.gitbook/assets/en-solwal-swap-source.png" alt="Bán toàn bộ ở chế độ ví"><figcaption><p>Ví nguồn: hai chế độ ví / khóa riêng</p></figcaption></figure>

Nếu dùng chế độ “Khóa riêng”, nhập khóa riêng theo hướng dẫn (đừng thao tác trong môi trường không tin cậy).

<figure><img src="../../.gitbook/assets/en-solwal-swap-private-key.png" alt="Bán toàn bộ ở chế độ khóa riêng"><figcaption><p>Chế độ khóa riêng: nhập khóa riêng rồi mới làm mới danh sách</p></figcaption></figure>

### 2. Tích token cần bán

Danh sách hiển thị ký hiệu token, địa chỉ, giá trị và số dư. Có thể tích tay, hoặc đặt “Tự tích ≥ $”rồi bấm “Tích” (giá trị demo thường là 1, có thể đổi tùy nhu cầu). Trang tổng hợp số token đã chọn, giá trị đã chọn, tổng giá trị ví…

<figure><img src="../../.gitbook/assets/en-solwal-swap-list.png" alt="Danh sách token và tự tích"><figcaption><p>Danh sách token, ngưỡng tự tích và phần tổng hợp</p></figcaption></figure>

{% hint style="warning" %}
Bán hết là bán thật, có thể gặp trượt giá và lệnh không khớp. Hãy kiểm tra danh sách rồi mới gửi; khoản lớn nên thử một lệnh nhỏ trước.
{% endhint %}

### 3. Xác nhận và ký

Kiểm tra dòng phí (**Phí: 1%**) rồi gửi giao dịch, xác nhận trong ví. Lệnh hoán đổi thất bại không thu phí dịch vụ nền tảng, nhưng phí mạng có thể đã phát sinh.

<figure><img src="../../.gitbook/assets/en-solwal-swap-submit.png" alt="Xác nhận và dòng phí"><figcaption><p>Phần tổng hợp và dòng phí: ký gửi sau khi Connect</p></figcaption></figure>

## Kết quả và lưu ý

* Trang báo thành công và số dư SOL tăng, có thể đối chiếu trên [Solscan](https://solscan.io).
* Phí dịch vụ là 1% trên SOL nhận được khi khớp lệnh.
* Tài khoản rỗng không tự đóng; khi cần hãy dùng thu hồi rent.

## Câu hỏi thường gặp

### Q: Có bắt buộc bán hết token không?

**A:** Không. Phải tích chọn thì mới bán; có thể tích hàng loạt theo ngưỡng giá trị.

### Q: Vì sao phải để lại ít SOL?

**A:** Để trả phí mạng và phí dịch vụ 1%. Số dư quá thấp có thể không gửi được giao dịch.

### Q: Danh sách trống thì làm sao?

**A:** Bấm “Làm mới danh sách”. Nếu vẫn trống thì có thể do không có tài sản, node chậm, hoặc token tạm thời không giao dịch được.

### Q: Giao dịch thất bại có bị trừ phí dịch vụ không?

**A:** Hoán đổi thất bại không thu phí dịch vụ nền tảng; Gas on-chain vẫn có thể phát sinh.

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
