---
description: "Đóng tài khoản token của ví hiện tại để thu hồi rent; phí dịch vụ 5% số tiền thu hồi."
---

# Thu hồi rent Solana

Trên Solana, mỗi tài khoản token giữ khoảng **0.00204 SOL** làm rent. Công cụ **thu hồi rent** của GTokenTool quét và đóng những tài khoản token rỗng hoặc không còn dùng, trả rent về ví. Hỗ trợ Token-2022. Trang có hai chế độ “Ví hiện tại”và “Nhập ví hàng loạt”; cách dùng hàng loạt xem [hướng dẫn thu hồi rent hàng loạt](rent-bulk-withdrawal.md).

Phí dịch vụ là **5%** số tiền thu hồi (khoảng **0.0001 SOL** mỗi tài khoản). Số dư ví phải lớn hơn **0.001 SOL** mới thu hồi được (để trả phí mạng).

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Ví từng nhận token, đang có tài khoản rỗng hoặc tài khoản có thể đóng.
3. Ví còn ít nhất khoảng **0.001 SOL** để trả phí mạng.
4. Chọn mạng **Solana Mainnet**. Ảnh demo có thể hiện “Connect”khi chưa kết nối thật; khi thao tác hãy kết nối và chọn mainnet.

## Các bước thao tác

### 1. Mở thu hồi rent và kết nối ví

Mở trang: [https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)

Chọn **Solana Mainnet**, bấm “Connect”. Mặc định trang đang ở tab “Ví hiện tại”.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-top.png" alt="Thu hồi rent ví hiện tại"><figcaption><p>Đóng tài khoản - thu hồi Solana (ví hiện tại)</p></figcaption></figure>

### 2. Đọc lưu ý an toàn và lọc tài khoản

Nhất định mở “Lưu ý an toàn, đọc qua một lần”trước:

1. Thu hồi tài khoản rỗng thường không ảnh hưởng gì, cứ yên tâm nhận rent tương ứng.
2. Thu hồi **tài khoản còn token** sẽ burn token hoặc NFT trước rồi mới đóng, hãy chắc chắn chúng không còn giá trị.
3. Số tiền thu hồi đến từ chính việc đóng tài khoản, không liên quan số token bên trong (giữ 1 hay 100.000 token thì rent như nhau).
4. Số tiền ước tính có thể lệch chút so với thực tế, lấy theo kết quả thực hiện.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-safety-notice.png" alt="Lưu ý an toàn"><figcaption><p>Lớp phủ lưu ý an toàn</p></figcaption></figure>

Có thể lọc “Tất cả / Tài khoản rỗng”, rồi “Chọn tất cả”hoặc tích từng mục. Bật “Thu hồi tài khoản rỗng”để đóng luôn các tài khoản rỗng.

### 3. Xác nhận và ký thu hồi

Kiểm tra “Dự kiến thu hồi”và số tài khoản sẽ đóng, bấm nút trên trang để bắt đầu, rồi xác nhận trong ví. Dòng phí sẽ ghi phí dịch vụ lần này là 5%.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-list.png" alt="Danh sách token và thu hồi tài khoản rỗng"><figcaption><p>Danh sách token và công tắc “Thu hồi tài khoản rỗng”</p></figcaption></figure>

{% hint style="danger" %}
Tài khoản còn token một khi đã burn thì không thể hoàn tác. Hãy xem lại lần nữa xem trong danh sách có token hay NFT nào còn giá trị không.
{% endhint %}

### 4. Khi cần nhập nhiều khóa riêng

Chuyển sang tab “Nhập ví hàng loạt” (URL đổi thành `rentRecovery?mode=batch`), quy trình xem hướng dẫn hàng loạt. Cũng có thể vào từ [lối hàng loạt](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery) (sẽ nhảy về chế độ hàng loạt của cùng trang).

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-batch-mode.png" alt="Tab nhập ví hàng loạt"><figcaption><p>Chế độ “Nhập ví hàng loạt”trên cùng trang</p></figcaption></figure>

## Kết quả và lưu ý

* Trang báo thu hồi thành công, SOL trong ví tăng, có thể đối chiếu giao dịch trên [Solscan](https://solscan.io).
* Mỗi tài khoản đóng được trả lại khoảng **0.00204 SOL**, trong đó khoảng 5% là phí dịch vụ.
* Với USDC và các trường hợp tương tự, quy tắc lấy theo ghi chú ở chế độ hàng loạt; ở chế độ ví hiện tại, hãy dựa trên những tài khoản chọn được trong danh sách.

## Câu hỏi thường gặp

### Q: Rent tài khoản Solana là gì?

**A:** Mỗi tài khoản token phải giữ một lượng SOL nhất định mới tồn tại; đóng tài khoản thì khoản rent đó được trả lại.

### Q: Tài khoản rỗng và tài khoản còn token khác nhau thế nào?

**A:** Tài khoản rỗng có số dư 0, đóng là lấy lại rent. Tài khoản còn token sẽ bị hủy số dư trước rồi mới đóng, quá trình không thể hoàn tác.

### Q: Vì sao báo không đủ số dư?

**A:** Ví cần hơn khoảng 0.001 SOL để trả phí mạng. Có thể nạp thêm ít SOL rồi thử lại.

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
