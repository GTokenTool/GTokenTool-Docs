---
description: "Thu gom Solana hàng loạt: gom SOL hoặc token trong nhiều ví về một địa chỉ nhận."
---

# Hướng dẫn thu gom hàng loạt Solana

Công cụ thu gom hàng loạt của GTokenTool dùng để gom SOL hoặc token SPL trong **nhiều ví** về **cùng một địa chỉ nhận**. Sau khi nhập các ví cần thu gom, chọn cách chạy 「gửi toàn bộ / số lượng thu gom / giữ lại số dư」rồi thực hiện hàng loạt, đỡ phải chuyển từng ví một.

Phí dịch vụ nền tảng là **0.0005 SOL / địa chỉ** (tính trên số địa chỉ thực tế được thu gom). Theo mô tả trên trang, mỗi giao dịch đóng được khoảng **8** ví SOL hoặc khoảng **5** ví token; con số cụ thể lấy theo thông báo trước khi gửi.

## Video hướng dẫn

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), dùng để kết nối trang và đối chiếu kết quả.
2. Khóa riêng của các ví cần thu gom (hoặc ví đã lưu trong 「Trợ lý ví cục bộ」), cùng địa chỉ nhận cuối cùng.
3. Mỗi ví gửi để lại ít SOL trả phí mạng; phí dịch vụ tính theo địa chỉ được thu gom.
4. Chọn mạng **Mainnet (Main)**. Ảnh demo có thể vẫn hiện 「Connect」; khi thao tác thật hãy kết nối và chọn mainnet.
5. Trước khi nhập khóa riêng nên dùng ví ít tiền, chuyên để thu gom; khóa riêng chỉ ký trên trình duyệt, không tải lên máy chủ, nhưng vẫn phải tự giữ an toàn thiết bị và môi trường.

## Các bước thao tác

### 1. Mở trang thu gom hàng loạt

Mở trang: [https://sol.gtokentool.com/zh-CN/batchTool/gather](https://sol.gtokentool.com/zh-CN/batchTool/gather)

Chọn **Solana Mainnet** ở góc phải trên, bấm 「Connect」để kết nối ví nếu cần.

<figure><img src="../../.gitbook/assets/02-batch-gather-form-top.png" alt="Phần trên trang thu gom hàng loạt"><figcaption><p>Thu gom hàng loạt: thiết lập nhận và danh sách ví</p></figcaption></figure>

### 2. Điền địa chỉ nhận và token cần thu gom

* **Địa chỉ nhận**: nơi tài sản sẽ về sau khi gom, phải kiểm tra thật kỹ.
* **Mint token**: địa chỉ token cần gom; **để trống thì gom SOL**. Hỗ trợ Token-2022 (kể cả token có phí), chi tiết lấy theo ghi chú trên trang.

### 3. Nhập các ví cần thu gom

Trong danh sách ví bấm 「Nhập ví」. Có thể chọn:

* **Trợ lý ví cục bộ**: dùng ví đã lưu trên máy
* **Nhập thủ công**: dán hoặc tải lên khóa riêng (mỗi dòng một khóa)

<figure><img src="../../.gitbook/assets/02-batch-gather-import-menu.png" alt="Menu nhập ví"><figcaption><p>Lối vào nhập ví</p></figcaption></figure>

Lần đầu nhập thủ công, trang sẽ bật thông báo an toàn: khóa riêng chỉ dùng cục bộ để ký, nền tảng không lưu; môi trường Web3 vẫn có rủi ro, nên dùng ví phụ ít tiền và xác nhận đang ở đúng trang chính thức.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-security-warning.png" alt="Cảnh báo an toàn khi nhập"><figcaption><p>Cảnh báo an toàn trước khi nhập</p></figcaption></figure>

Trong hộp nhập, dán khóa riêng hoặc tải tệp lên, có thể chọn lưu đồng thời vào trợ lý ví cục bộ, rồi xác nhận nhập.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-modal.png" alt="Hộp nhập ví thủ công"><figcaption><p>Nhập ví thủ công</p></figcaption></figure>

Sau khi nhập, danh sách hiện địa chỉ, số dư SOL và các thông tin khác. Dùng 「Làm mới」để cập nhật số dư, xóa bớt những ví không cần.

### 4. Chọn cách thu gom

Trong 「Chọn cách thu gom」chọn một mục (đừng đặt các mục xung đột nhau):

* **Gửi toàn bộ / Gom toàn bộ**: chuyển tối đa số dư khả dụng của token (hoặc SOL)
* **Số lượng thu gom**: mỗi ví chuyển một lượng cố định
* **Giữ lại số dư**: mỗi ví giữ lại một lượng, phần còn lại chuyển đi

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-send-all.png" alt="Cách thu gom gửi toàn bộ"><figcaption><p>Cách thu gom: gửi toàn bộ</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-fixed-amount.png" alt="Cách thu gom số lượng chỉ định hoặc giữ lại số dư"><figcaption><p>Cách thu gom: số lượng / giữ lại số dư (phí 0.0005 SOL / địa chỉ)</p></figcaption></figure>

### 5. Chọn ví và thực hiện thu gom

Tích các ví muốn tham gia rồi bấm 「Thu gom」. Hệ thống sẽ hỏi lại địa chỉ nhận — **trên chuỗi không thể đảo ngược, hãy kiểm tra thật kỹ**. Xác nhận rồi chờ chạy xong; có thể làm mới để xem số dư đã về địa chỉ nhận chưa.

{% hint style="warning" %}
Hãy chắc chắn địa chỉ nhận đúng trước khi chạy. Khóa riêng chỉ dùng cục bộ để ký; nếu lo về an toàn, hãy thử bằng ví mới với số tiền nhỏ trước khi chạy hàng loạt.
{% endhint %}

## Kết quả và lưu ý

* Số dư trong danh sách giảm, số dư địa chỉ nhận tăng và tra được giao dịch tương ứng trên Solscan tức là đã gom thành công.
* Phí **0.0005 SOL / địa chỉ**; quy mô đóng gói khoảng 8 ví SOL hoặc 5 ví token mỗi giao dịch, lấy theo trang.
* Ví gửi thiếu SOL trả phí mạng thì địa chỉ đó có thể thất bại; nạp thêm SOL rồi chạy lại các mục lỗi.

## Câu hỏi thường gặp

### Q: Vì sao một số địa chỉ thu gom thất bại?

**A:** Thường là ví đó không đủ SOL trả phí mạng, hoặc lúc đó mạng tắc. Nạp thêm ít SOL cho địa chỉ lỗi, làm mới rồi thử lại.

### Q: Nền tảng có lưu khóa riêng không?

**A:** Không. Việc ký diễn ra trên trình duyệt, nền tảng không lưu khóa riêng. Vẫn nên dùng ví phụ ít tiền và kiểm tra đúng tên miền chính thức.

### Q: Có thu gom được Token-2022 không?

**A:** Được, trang hỗ trợ Token-2022 (kể cả token có phí); chi tiết tương thích lấy theo ghi chú cạnh biểu mẫu.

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
