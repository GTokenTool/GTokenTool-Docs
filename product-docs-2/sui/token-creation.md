---
description: "Phát hành token trên Sui bằng một cú nhấp: kết nối ví, điền tham số rồi ký là xong."
---

# Hướng dẫn tạo token trên chuỗi Sui

Công cụ phát hành token trên Sui của GTokenTool không cần viết code: kết nối ví, điền tên và ký hiệu, tải Logo lên, ký một lần là token đã lên chuỗi Sui. Tên, ký hiệu và độ chính xác được ghi vào metadata on-chain, phát hành xong không sửa được nữa; tổng cung quyết định số token mint lần đầu.

Phí dịch vụ nền tảng là **10 SUI / lệnh**, Gas on-chain trả riêng.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Chưa cài hai ví trên thì ví Web3 OKX cũng dùng được.
3. Trong ví nên có sẵn ít nhất **11 SUI**: phí dịch vụ 10 SUI, cộng thêm Gas on-chain; thiếu số dư sẽ khiến phát hành thất bại.
4. Phát hành trên điện thoại nên dùng ví Web3 OKX, đừng dùng ví TP vì TP không tải được Logo.

## Các bước thao tác

### 1. Mở trang tạo token và kết nối ví

Tạo token: [https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

Vào trang, kiểm tra ở góc phải trên xem mạng đang là **Mainnet**, nhấp 「Kết nối ví」rồi cấp quyền trong tiện ích ví hiện ra. Kết nối xong, góc phải trên sẽ hiển thị địa chỉ ví của bạn.

<figure><img src="../.gitbook/assets/en-sui3-create-token-connect.png" alt="Kết nối ví ở góc phải trên"><figcaption><p>Kiểm tra Mainnet ở góc phải trên rồi nhấp 「Kết nối ví」</p></figcaption></figure>

### 2. Điền thông tin cơ bản

Khu 「Thông tin cơ bản」có bốn mục cần điền:

* **Tên token:** tối đa 32 ký tự, chỉ dùng chữ cái, chữ số và dấu câu tiếng Anh.
* **Ký hiệu token:** trong 8 ký tự, ký tự đầu không được là chữ số.
* **Độ chính xác:** khuyến nghị 9; với độ chính xác 9, tổng cung tối đa là 10,000,000,000.
* **Tổng cung:** chỉ điền số nguyên, toàn bộ được mint vào ví đang kết nối.

<figure><img src="../.gitbook/assets/en-sui3-create-token-base-info.png" alt="Điền thông tin cơ bản"><figcaption><p>Thông tin cơ bản: tên, ký hiệu, độ chính xác, tổng cung</p></figcaption></figure>

### 3. Tải Logo và mô tả (không bắt buộc)

* **Logo token (bắt buộc):** hỗ trợ PNG / JPG / GIF / WebP, có thể tải ảnh lên hoặc dán thẳng link ảnh; nên dùng ảnh vuông (1000×1000).
* **Mô tả token (không bắt buộc):** viết một đoạn giới thiệu dự án, tối đa 320 ký tự, sẽ được ghi vào metadata cùng Logo.

### 4. Chọn tùy chọn tính năng

「Tùy chọn tính năng」thay đổi năng lực của hợp đồng on-chain, phát hành xong không bổ sung được, hãy chọn theo nhu cầu:

* **Bật danh sách đen:** sau khi phát hành có thể đưa địa chỉ chỉ định vào danh sách đen ở 「Quản lý token → Chặn」.
* **Tự đặt đuôi địa chỉ:** phần đuôi được ghi vào tên module của hợp đồng, chỉ dùng chữ thường.

<figure><img src="../.gitbook/assets/en-sui3-create-token-features.png" alt="Tùy chọn tính năng"><figcaption><p>Tùy chọn tính năng: danh sách đen, tự đặt đuôi</p></figcaption></figure>

### 5. Xác nhận phát hành và ký

Kiểm tra 「Phí triển khai: **10 SUI**」(Gas on-chain trả riêng), nhấp 「Phát hành」rồi xác nhận cấp quyền và thanh toán trong ví:

<figure><img src="../.gitbook/assets/en-sui3-create-token-launch.png" alt="Nút phát hành và phí"><figcaption><p>Khu phát hành: phí triển khai 10 SUI</p></figcaption></figure>

Triển khai thành công, bạn có thể xem giao dịch và thông tin token trên [trình duyệt Sui](https://suiscan.xyz/):

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-43.png" alt=""><figcaption><p>Trang token trên Suiscan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-26.png" alt="" width="497"><figcaption><p>Thông tin token trên Suiscan</p></figcaption></figure>

## Kết quả và lưu ý

* Trang hiển thị mã giao dịch và tra được giao dịch đó trên Suiscan là phát hành thành công.
* Phí dịch vụ là **10 SUI / lệnh**, Gas on-chain trả riêng; thiếu số dư sẽ thất bại ngay.
* Tên, ký hiệu, độ chính xác và tùy chọn tính năng được ghi vào hợp đồng on-chain, **phát hành xong không sửa hay bổ sung được**, hãy kiểm tra kỹ trước khi gửi.
* Tổng cung ban đầu được mint hết vào ví đang kết nối; sau khi phát hành có thể mint thêm hoặc sửa metadata ở 「Quản lý token」.
* Lần đầu phát hành nên thử với tham số nhỏ, chắc chắn ổn rồi mới phát hành chính thức.

## Câu hỏi thường gặp

### Q: Phát hành xong có sửa được tên, ký hiệu hay tổng cung không?

**A:** Tên, ký hiệu và độ chính xác không sửa được; tổng cung ban đầu do lúc phát hành quyết định. Sau đó có thể mint thêm qua 「Quản lý token → Mint token」, nhưng phải còn quyền mint thêm.

### Q: Vì sao bắt buộc phải tải Logo?

**A:** Logo được ghi lên chuỗi cùng metadata, ví và trình duyệt khối đọc dữ liệu này để hiển thị biểu tượng token; để trống sẽ khiến phát hành thất bại.

### Q: Bật danh sách đen và tự đặt đuôi có tác dụng gì?

**A:** Danh sách đen giúp token có khả năng chặn địa chỉ, sau khi phát hành thao tác ở 「Quản lý token → Chặn」; đuôi tự đặt được ghi vào tên module, dễ nhận ra trên trình duyệt. Cả hai đều không bổ sung được sau khi phát hành.

### Q: Tạo token thu bao nhiêu phí dịch vụ?

**A:** Hiện là **10 SUI / lệnh**, cộng Gas on-chain; số cụ thể lấy theo 「Phí triển khai」hiển thị trên trang.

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
