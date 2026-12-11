---
description: "Chuyển nhiều-nhiều trên Sui: ghép tự do giữa ví gửi và địa chỉ nhận."
---

# Hướng dẫn chuyển nhiều-nhiều trên chuỗi Sui

Chế độ 「Chuyển nhiều-nhiều」của công cụ chia hàng loạt GTokenTool cho phép **ghép tự do nhiều ví gửi với nhiều địa chỉ nhận**, dùng số lượng đồng nhất, tự đặt số lượng theo từng địa chỉ nhận, hoặc để mỗi ví gửi chuyển toàn bộ số dư khả dụng. Phù hợp khi một bên dự án vừa quản lý nhiều nhóm ví vừa chia cho nhiều nhóm địa chỉ.

Phí dịch vụ nền tảng lấy theo hiển thị trên trang, Gas on-chain trả riêng.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Private key của các ví gửi (mỗi dòng một key, chỉ hỗ trợ private key Sui Ed25519).
3. Danh sách địa chỉ nhận (mỗi dòng một địa chỉ, tự động loại trùng).
4. Mỗi ví gửi để lại một ít SUI trả Gas.

## Các bước thao tác

### 1. Mở trang nhiều-nhiều

Chuyển nhiều-nhiều: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)

Kiểm tra ở góc phải trên xem mạng đang là 「Mainnet」; cũng có thể chuyển sang từ khối 「Module này」bên phải. Trang đi theo ba bước 「Chuẩn bị → Xác nhận → Gửi hàng loạt」.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Kết nối ví ở góc phải trên"><figcaption><p>Kiểm tra Mainnet ở góc phải trên rồi nhấp 「Kết nối ví」</p></figcaption></figure>

### 2. Chọn token và chế độ số lượng

* **Token**: chọn SUI hoặc token cụ thể cần gửi;
* **Chế độ số lượng**:
  * **Số lượng cố định**: mỗi địa chỉ nhận cùng một số lượng;
  * **Số lượng tự đặt**: đặt số lượng riêng cho từng địa chỉ nhận;
  * **Dùng toàn bộ số dư**: chuyển hết số dư khả dụng của ví gửi.

### 3. Điền ví gửi và địa chỉ nhận

* **Ví gửi (private key)**: mỗi dòng dán một private key, hoặc tải tệp lên; chỉ hỗ trợ private key Sui Ed25519;
* **Địa chỉ nhận**: mỗi dòng một địa chỉ, hoặc tải tệp lên; địa chỉ được tự động loại trùng.

<figure><img src="../.gitbook/assets/en-sui3-multisender-setup.png" alt="Cài đặt nhiều-nhiều"><figcaption><p>Chế độ số lượng, ví gửi và địa chỉ nhận</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-multisender-amounts.png" alt="Số lượng và gửi"><figcaption><p>Số lượng mỗi địa chỉ nhận, tra số dư và sơ đồ gửi-nhận</p></figcaption></figure>

### 4. Đặt số lượng cho từng địa chỉ nhận

Trong 「Số lượng mỗi địa chỉ nhận」điền số lượng mà ví gửi chuyển cho từng địa chỉ nhận (chế độ số lượng cố định).

### 5. Tra số dư và gửi

Nhấp 「Tra số dư」để kiểm tra số dư ví gửi và bảng gửi-nhận, xác nhận rồi sang 「Xác nhận → Gửi hàng loạt」và xác nhận từng giao dịch trong ví.

## Kết quả và lưu ý

* Gửi xong có thể đối chiếu từng giao dịch trên Suiscan; trang hiển thị sơ đồ gửi-nhận và kết quả.
* Private key chỉ dùng trong trình duyệt này để ký tại máy, không tải lên; hãy xuất và sao lưu trước khi bắt đầu.
* Ví gửi không đủ số dư trả Gas thì giao dịch của ví đó có thể thất bại, nạp thêm rồi thử lại.
* Phí dịch vụ và cách gộp lô lấy theo hiển thị trên trang, Gas on-chain trả riêng.

## Câu hỏi thường gặp

### Q: Số ví gửi có phải bằng số địa chỉ nhận không?

**A:** Không cần. Hai bên ghép tự do, quan hệ gửi do chế độ số lượng và 「Số lượng mỗi địa chỉ nhận」quyết định.

### Q: Hỗ trợ định dạng private key nào?

**A:** Chỉ hỗ trợ private key Sui Ed25519 (mỗi dòng một key), có thể xuất từ ví rồi dán hoặc tải tệp lên.

### Q: Địa chỉ có bị trùng không?

**A:** Địa chỉ nhận được tự động loại trùng, bạn không cần xử lý thủ công.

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
