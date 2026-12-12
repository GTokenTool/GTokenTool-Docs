---
description: "Chuyển token từ ví hiện tại hoặc ví đã nhập sang địa chỉ đích; phí dịch vụ khoảng 0.001 SOL/ví."
---

# Di chuyển tài sản Solana

Công cụ **di chuyển tài sản trong ví** của GTokenTool dùng để chuyển token từ ví nguồn sang địa chỉ nhận đích. Hỗ trợ **một ví** (ví đang kết nối) và **nhiều ví** (nhập vào rồi di chuyển hàng loạt). Phù hợp khi đổi ví, gom tài sản hoặc tách rủi ro.

Phí nền tảng hiển thị tạm thời trên trang: **khoảng 0.001 SOL / ví** (phần trợ giúp ghi mỗi tài khoản token chuyển ra là 0.001 SOL, trang ước tính theo 0.001 SOL/ví). Nếu bên nhận chưa có tài khoản token tương ứng, bên gửi còn phải trả khoảng **0.00204 SOL** rent cho mỗi tài khoản. Công cụ **không đóng** tài khoản token rỗng và **không hoàn** rent.

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Ví nguồn đủ SOL: trả phí dịch vụ, phí mạng và rent cho tài khoản token mà bên nhận tạo mới.
3. Địa chỉ nhận chính xác (kiểm tra nhiều lần, giao dịch on-chain không thể đảo ngược).
4. Chọn mạng **Solana Mainnet**. Ảnh demo có thể hiện “Connect”khi chưa kết nối thật; khi thao tác hãy kết nối ví và chọn mainnet.

## Các bước thao tác

### 1. Mở trang di chuyển và kết nối ví

Mở trang: [https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)

Chọn **Solana Mainnet** ở góc phải trên, bấm “Connect”để kết nối ví.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-source.png" alt="Di chuyển tài sản một ví"><figcaption><p>Ví nguồn: một ví / nhiều ví</p></figcaption></figure>

### 2. Một ví: tích tài sản và điền địa chỉ nhận

Mặc định chế độ “Một ví”sẽ quét ví đang kết nối. Có thể bấm “Làm mới danh sách”, dùng “Chọn tất cả”hoặc tích từng mục; khi cần thì bật “Bao gồm chuyển SOL”.

Trong “Nhập địa chỉ nhận”điền địa chỉ đích. Phần cuối trang tổng hợp số ví đã chọn, số token và phí dự kiến.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-list.png" alt="Danh sách token"><figcaption><p>Làm mới danh sách, tích tài sản và “Bao gồm chuyển SOL”</p></figcaption></figure>

### 3. Nhiều ví: nhập rồi mới di chuyển (tùy chọn)

Chuyển sang “Nhiều ví”, bấm “Nhập ví”, có thể chọn:

* **Trợ lý ví cục bộ**
* **Nhập ví thủ công**

Khi nhập thủ công, dán khóa riêng theo dòng hoặc tải tệp lên; hệ thống tự loại trùng. Cũng có thể tích “Lưu đồng thời vào trợ lý ví cục bộ”.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-multi-wallet.png" alt="Chế độ nhiều ví"><figcaption><p>Chế độ nhiều ví: nhập ví rồi di chuyển hàng loạt</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-menu.png" alt="Menu nhập ví"><figcaption><p>Menu nhập: trợ lý ví cục bộ / nhập ví thủ công</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-modal.png" alt="Hộp nhập ví"><figcaption><p>Nhập thủ công: mỗi dòng một khóa riêng, có thể tải tệp lên</p></figcaption></figure>

{% hint style="warning" %}
Khóa riêng chỉ dùng cục bộ để ký. Xong những thao tác có liên quan khóa riêng nên đổi sang ví khác; tuyệt đối không dán khóa riêng trong môi trường không tin cậy.
{% endhint %}

### 4. Kiểm tra phí và xác nhận di chuyển

Khi địa chỉ nhận và tài sản đã tích đều đúng, bấm nút di chuyển và xác nhận ký trong ví. Phí mạng thực tế có thể lệch chút ít, lấy theo kết quả on-chain.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-receive.png" alt="Địa chỉ nhận và phí"><figcaption><p>Địa chỉ nhận, tổng hợp và phí; ký sau khi Connect</p></figcaption></figure>

## Kết quả và lưu ý

* Trên [Solscan](https://solscan.io) thấy tài sản về địa chỉ đích tức là đã di chuyển thành công.
* Phí lấy theo ghi chú cuối trang (khoảng 0.001 SOL/ví; bên nhận tạo ATA mới khoảng 0.00204 SOL/cái, do bên gửi trả).
* Di chuyển chỉ chuyển tài sản, không thay đổi quyền của hợp đồng token; cũng không đóng tài khoản rỗng hay hoàn rent. Muốn thu hồi rent, hãy dùng [thu hồi rent](rent-withdrawal.md).

## Câu hỏi thường gặp

### Q: Di chuyển có ảnh hưởng quyền token hay quyền lợi airdrop không?

**A:** Thường là không. Chỉ chuyển lượng nắm giữ sang địa chỉ mới; cấu hình hợp đồng và các quyền không đổi. Chỉ cần chưa burn hay chưa bán thì quyền lợi gắn với lượng nắm giữ vẫn đi theo địa chỉ.

### Q: Vì sao phí dự kiến và phí thực tế lệch nhau?

**A:** Bên nhận thiếu tài khoản token sẽ tốn thêm rent; phí mạng cũng dao động. Hãy lấy theo kết quả sau khi giao dịch chạy.

### Q: Có tiện đóng tài khoản rỗng để lấy lại rent được không?

**A:** Công cụ này không đóng tài khoản rỗng. Hãy sang trang thu hồi rent để xử lý.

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
