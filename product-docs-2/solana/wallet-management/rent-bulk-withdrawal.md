---
description: "Đóng tài khoản và lấy lại rent hàng loạt ở chế độ 「Nhập ví hàng loạt」của trang thu hồi rent; phí dịch vụ 5%."
---

# Thu hồi rent hàng loạt Solana

Thu hồi rent hàng loạt và thu hồi rent ở 「Ví hiện tại」là **hai tab** của cùng một công cụ. Mở lối hàng loạt sẽ nhảy tới:

[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)

(`/walletManagement/batchRentRecovery` cũng chuyển hướng về địa chỉ trên.)

Ở chế độ này có thể nhập khóa riêng của nhiều ví, quét và đóng tài khoản nhàn rỗi trong một lần. Phí dịch vụ vẫn là **5%** số tiền thu hồi. Trang ghi: mỗi địa chỉ cần khoảng **0.00001 GAS**, số dư lớn hơn **0.001 SOL** mới thu hồi được; **nên dùng ví trả hộ**, ví trả hộ sẽ thanh toán GAS. **USDC không được thu hồi.**

## Video hướng dẫn

{% embed url="https://youtu.be/gRyFP1W362k" %}

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), dùng để kết nối và (tùy chọn) trả hộ Gas.
2. Danh sách khóa riêng của các ví cần thu hồi (mỗi dòng một khóa), hoặc tệp có thể tải lên.
3. Ví trả hộ hoặc từng ví cần thu hồi để đủ SOL (khuyến nghị dùng ví trả hộ).
4. Chọn mạng **Solana Mainnet**. Ảnh demo có thể chưa kết nối thật; khi thao tác hãy chọn mainnet.

## Các bước thao tác

### 1. Mở chế độ hàng loạt

Mở: [https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)

Xác nhận đang ở tab 「Nhập ví hàng loạt」, tiêu đề vẫn là 「Đóng tài khoản - thu hồi Solana」, dòng phụ nói về việc đóng tài khoản nhàn rỗi hàng loạt để lấy lại rent.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-top.png" alt="Biểu mẫu thu hồi rent hàng loạt"><figcaption><p>Nhập ví hàng loạt: phí dịch vụ, nhập ví và đóng toàn bộ tài khoản</p></figcaption></figure>

Cũng có thể vào bằng cách chuyển tab từ trang [thu hồi rent](rent-withdrawal.md).

### 2. Nhập ví

Bấm 「Nhập ví」, chọn 「Trợ lý ví cục bộ」hoặc 「Nhập ví thủ công」. Khi nhập thủ công, dán khóa riêng theo dòng hoặc tải tệp lên, hệ thống tự loại trùng; có thể tích 「Lưu đồng thời vào trợ lý ví cục bộ」.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-import-modal.png" alt="Hộp nhập hàng loạt"><figcaption><p>Hộp nhập ví (mỗi dòng một khóa riêng)</p></figcaption></figure>

{% hint style="warning" %}
Khóa riêng chỉ được ký cục bộ. Sau khi dùng tính năng có liên quan khóa riêng nên đổi ví kịp thời; đừng vì ngại phiền mà bỏ qua an toàn.
{% endhint %}

Sau khi nhập có thể xem: địa chỉ ví, tổng số tài khoản, tài khoản rỗng, SOL nhận được, trạng thái, số dư… Có thể bấm 「Làm mới ví」để quét lại.

### 3. Chọn phạm vi đóng

Mặc định chỉ xử lý tài khoản rỗng. Bật 「Đóng toàn bộ tài khoản」sẽ đóng tất cả tài khoản quét được — **tài khoản còn token sẽ bị hủy token bên trong trước**, không chỉ tài khoản rỗng. Hãy chắc chắn chúng không còn giá trị rồi mới bật.

### 4. Trả hộ Gas và địa chỉ nhận (khuyến nghị)

Bật 「Trả hộ Gas (khuyến nghị)」để ví có số dư dồi dào thanh toán GAS cần thiết cho từng địa chỉ.

「Địa chỉ nhận」cho phép đưa SOL thu hồi về một địa chỉ chỉ định; để trống thì về chính tài khoản tương ứng. Cũng có thể chọn 「Ví hiện tại」.

### 5. Xác nhận thu hồi

Kiểm tra phần tổng hợp (tổng số tài khoản, SOL nhận được, số lượng đã chọn…) rồi bấm 「Thu hồi」và hoàn tất ký. Xong bấm 「Làm mới ví」để kiểm tra trạng thái.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-list.png" alt="Danh sách ví hàng loạt"><figcaption><p>Danh sách ví: địa chỉ, số tài khoản, SOL nhận được và trạng thái</p></figcaption></figure>

{% hint style="danger" %}
1. Đóng tài khoản còn token sẽ hủy token/NFT, không thể hoàn tác.
2. Số tiền thu hồi không liên quan số token bên trong, chỉ phụ thuộc rent trả lại khi đóng tài khoản.
3. Số ước tính và thực tế có thể lệch đôi chút.
4. Mỗi địa chỉ cần khoảng 0.00001 GAS, số dư phải lớn hơn 0.001 SOL; khuyến nghị trả hộ.
5. USDC không được thu hồi.
{% endhint %}

## Kết quả và lưu ý

* Trạng thái cập nhật và SOL đã về (địa chỉ cũ hoặc địa chỉ nhận chỉ định), có thể đối chiếu trên [Solscan](https://solscan.io).
* Phí dịch vụ 5%; cụ thể lấy theo dòng 「Phí」trên trang.
* Dùng chung logic đóng tài khoản với chế độ 「Ví hiện tại」, chỉ khác là hỗ trợ nhiều khóa riêng cùng lúc.

## Câu hỏi thường gặp

### Q: Có thể gom rent về một địa chỉ không?

**A:** Được. Điền 「Địa chỉ nhận」là xong; để trống thì về từng tài khoản tương ứng.

### Q: Ví nhập vào không có SOL có thu hồi được không?

**A:** Được, nếu bật trả hộ Gas và ví trả hộ thanh toán phí mạng. Nhớ để ví trả hộ đủ số dư.

### Q: Khác gì so với thu hồi rent ở 「Ví hiện tại」?

**A:** Là hai tab của cùng một trang. Ví hiện tại xử lý ví đã kết nối; chế độ hàng loạt nhập được nhiều khóa riêng để xử lý một lần.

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
