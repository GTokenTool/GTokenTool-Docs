---
description: "Đổi 1:1 giữa SOL và WSOL; trang ghi miễn phí có thời hạn, mở gói chỉ hỗ trợ toàn bộ."
---

# Đổi WSOL

Công cụ **đổi WSOL** của GTokenTool dùng để đổi qua lại giữa SOL gốc và Wrapped SOL (WSOL) theo tỷ lệ **1 SOL = 1 WSOL**, không qua AMM, không trượt giá. Phù hợp khi cần WSOL để tham gia DeFi, làm market maker hoặc giao dịch hàng loạt.

Phí trên trang ghi là **miễn phí có thời hạn** (không thu phí dịch vụ). Lần đầu gói SOL thành WSOL sẽ tự tạo tài khoản token WSOL, giữ khoảng **0.00204 SOL** rent; mở gói và đóng tài khoản thì rent được trả lại. Do cơ chế, **WSOL → SOL chỉ đổi được toàn bộ**.

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Khi gói cần đủ SOL (gồm lượng định gói, rent và phí mạng); khi mở gói thì trong ví phải có WSOL.
3. Chọn mạng **Solana Mainnet**. Ảnh demo có thể hiện “Connect”khi chưa kết nối thật; khi thao tác hãy kết nối và chọn mainnet.

## Các bước thao tác

### 1. Mở đổi WSOL và kết nối ví

Mở trang: [https://sol.gtokentool.com/zh-CN/walletManagement/WSOL](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)

Hướng mặc định là **SOL → WSOL**.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-top.png" alt="Biểu mẫu gói WSOL"><figcaption><p>Hướng gói: SOL ở trên, WSOL ở dưới</p></figcaption></figure>

### 2. Nhập số lượng và xác nhận gói

Nhập số tiền, hoặc dùng **25% / 50% / 75% / MAX**. Kiểm tra tỷ giá 1:1 rồi bấm kết nối/xác nhận và ký trong ví.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-bottom.png" alt="Xác nhận gói"><figcaption><p>1 SOL = 1 WSOL; xác nhận rồi ký</p></figcaption></figure>

### 3. Chuyển sang mở gói (WSOL → SOL)

Bấm mũi tên “Đổi”ở giữa để chuyển sang WSOL → SOL. Các nút phần trăm sẽ ẩn đi; trang luôn nhắc: đổi WSOL sang SOL chỉ được toàn bộ.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-unwrap.png" alt="Hướng mở gói WSOL"><figcaption><p>Chuyển sang WSOL → SOL (chỉ toàn bộ)</p></figcaption></figure>

{% hint style="warning" %}
Mở gói chỉ được toàn bộ. Nếu chỉ muốn chuyển ra một phần WSOL, hãy xử lý ở công cụ khác trước, hoặc chỉ gói đúng lượng cần dùng.
{% endhint %}

### 4. Xác nhận mở gói

Xác nhận rồi ký. Mở gói thành công và đóng tài khoản WSOL thì khoản rent đã khóa trước đó được trả lại.

## Kết quả và lưu ý

* Số dư SOL/WSOL trong ví thay đổi đúng như dự kiến, có thể đối chiếu trên [Solscan](https://solscan.io).
* Phí lấy theo ghi chú “miễn phí có thời hạn”trên trang; phí mạng vẫn do chuỗi thu.
* Khoảng 0.00204 SOL rent của lần gói đầu được trả lại khi đóng tài khoản WSOL (mở gói toàn bộ).

## Câu hỏi thường gặp

### Q: Có bị trượt giá không?

**A:** Không. Đây là gói/mở gói 1:1, không đi qua AMM.

### Q: Vì sao mở gói không đổi một phần được?

**A:** Do cơ chế tài khoản WSOL, trang yêu cầu đổi toàn bộ.

### Q: Vì sao gói xong SOL hụt một chút?

**A:** Ngoài lượng đã gói, lần đầu tạo tài khoản WSOL cần khoảng 0.00204 SOL rent, cộng thêm phí mạng.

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
