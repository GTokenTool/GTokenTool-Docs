---
description: "Chuyển khoản hàng loạt trên Sui: một ví chia SUI hoặc token cho nhiều địa chỉ."
---

# Hướng dẫn chuyển khoản hàng loạt trên chuỗi Sui

Công cụ chia hàng loạt của GTokenTool có bốn chế độ: **một gửi nhiều, nhiều gửi một, nhiều-nhiều và chuyển qua trung gian**. Hướng dẫn này nói về chế độ hay dùng nhất – 「Một gửi nhiều」: từ một ví gửi SUI hoặc token hàng loạt đến nhiều địa chỉ. Hỗ trợ dán địa chỉ hoặc tải danh sách Excel / CSV / TXT, dùng cùng một số lượng hoặc ngẫu nhiên trong khoảng.

Phí dịch vụ nền tảng là **2 SUI / lệnh** (lấy theo hiển thị trên trang), Gas on-chain trả riêng.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Trong ví có đủ SUI: ngoài số tiền chuyển còn phải trả phí dịch vụ và Gas on-chain.
3. Chuẩn bị danh sách địa chỉ nhận (mỗi dòng một địa chỉ, có thể kèm số lượng).

## Các bước thao tác

### 1. Mở trang chuyển khoản hàng loạt

Chuyển khoản hàng loạt: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

Kiểm tra ở góc phải trên xem mạng đang là 「Mainnet」rồi nhấp 「Kết nối ví」. Khối 「Module này」bên phải trang cho phép chuyển giữa bốn chế độ, hiện tại là 「Một gửi nhiều」.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Kết nối ví ở góc phải trên"><figcaption><p>Kiểm tra Mainnet ở góc phải trên rồi nhấp 「Kết nối ví」</p></figcaption></figure>

### 2. Chọn token cần gửi

Trong 「Đối tượng airdrop」nhấp vào token, chọn SUI hoặc token cụ thể cần gửi; bên phải sẽ hiển thị kiểu token, độ chính xác và số dư ví.

<figure><img src="../.gitbook/assets/en-sui3-batch-airdrop-token.png" alt="Chọn token airdrop"><figcaption><p>Đối tượng airdrop: chọn token và xem số dư</p></figcaption></figure>

### 3. Điền địa chỉ nhận

Trong 「Địa chỉ nhận」điền địa chỉ và số lượng theo từng dòng (`địa chỉ,số lượng`), hoặc:

* **Tải tệp lên**: nhập Excel / CSV / TXT (bảng gồm hai cột địa chỉ và số lượng);
* **Dán trực tiếp**: mỗi dòng một địa chỉ, hoặc cách nhau bằng dấu phẩy / dấu cách;
* Nếu chỉ điền địa chỉ, có thể dùng 「Số lượng đồng nhất」ở bên phải để điền bổ sung một lần.

<figure><img src="../.gitbook/assets/en-sui3-batch-recipients.png" alt="Điền địa chỉ nhận"><figcaption><p>Địa chỉ nhận: tải tệp lên hoặc điền địa chỉ và số lượng theo dòng</p></figcaption></figure>

### 4. Đặt số lượng

Trong khu 「Số lượng」chọn 「Số lượng đồng nhất」hoặc 「Ngẫu nhiên trong khoảng」, nhập số lượng rồi nhấp 「Áp dụng cho tất cả N địa chỉ」:

* **Số lượng đồng nhất**: mọi địa chỉ nhận cùng một số lượng;
* **Ngẫu nhiên trong khoảng**: mỗi địa chỉ nhận một số lượng ngẫu nhiên giữa mức nhỏ nhất và lớn nhất.

<figure><img src="../.gitbook/assets/en-sui3-batch-amounts.png" alt="Đặt số lượng"><figcaption><p>Số lượng: đồng nhất hoặc ngẫu nhiên trong khoảng, rồi áp dụng cho tất cả</p></figcaption></figure>

### 5. Gửi và xác nhận trong ví

Kiểm tra địa chỉ nhận và số lượng (số lượng phải khớp từng dòng với địa chỉ bên trái), nhấp nút gửi rồi xác nhận giao dịch trong ví.

<figure><img src="../.gitbook/assets/en-sui3-batch-fee.png" alt="Phí và gửi"><figcaption><p>Khu phí: kiểm tra tổng tiền, phí dịch vụ rồi gửi</p></figcaption></figure>

## Kết quả và lưu ý

* Trang báo thành công và tra được giao dịch tương ứng trên Suiscan nghĩa là lô đó đã gửi.
* Phí dịch vụ là **2 SUI / lệnh** (lấy theo hiển thị trên trang), Gas on-chain trả riêng.
* Địa chỉ và số lượng phải khớp theo từng dòng, số lượng lệch sẽ khiến kiểm tra thất bại.
* Hỗ trợ tải danh sách Excel / CSV / TXT, cũng có thể dán trực tiếp; kiểm tra địa chỉ trên trang trước khi gửi.
* Danh sách dài sẽ được xử lý theo lô, cần xác nhận từng lô trong ví.

## Câu hỏi thường gặp

### Q: Có gửi số lượng khác nhau cho từng địa chỉ được không?

**A:** Được. Điền 「địa chỉ,số lượng」theo từng dòng, hoặc dùng 「Ngẫu nhiên trong khoảng」để tạo hàng loạt số lượng khác nhau.

### Q: Hỗ trợ những định dạng danh sách nào?

**A:** Hỗ trợ dán trực tiếp, Excel, CSV, TXT; bảng cần có hai cột địa chỉ và số lượng, trang có sẵn mẫu để tải về.

### Q: Ba chế độ còn lại ở đâu?

**A:** Khối 「Module này」bên phải trang cho phép chuyển sang 「Nhiều gửi một」, 「Chuyển nhiều-nhiều」và 「Chuyển qua trung gian」.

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
