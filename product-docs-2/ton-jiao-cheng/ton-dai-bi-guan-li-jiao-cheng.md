---
description: Xem thông tin token, chuyển khoản, cùng mint thêm, đốt, cập nhật metadata và từ bỏ quyền sở hữu.
---

# Hướng dẫn quản lý token TON (xem, chuyển, mint thêm, đốt, từ bỏ quyền sở hữu)

Trang quản lý token liệt kê các Jetton mà ví đang giữ hoặc quản lý; nhấp vào một token để xem số dư, tổng cung, quản trị viên và metadata. Trang chi tiết token còn có chuyển khoản, mint thêm, đốt, cập nhật metadata và từ bỏ quyền sở hữu; mint thêm và từ bỏ quyền sở hữu mỗi thao tác thu 2 TON phí dịch vụ nền tảng, Gas trả riêng.

## Chuẩn bị

1. Ví Tonkeeper ([Hướng dẫn cài ví Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Ví đang giữ hoặc quản lý token mục tiêu; chỉ xem thông tin token thì không cần kết nối ví.
3. Tên, ký hiệu hoặc địa chỉ hợp đồng chính của Jetton mục tiêu.
4. Mint thêm và từ bỏ quyền sở hữu mỗi thao tác thu 2 TON phí dịch vụ; chuyển khoản, đốt, cập nhật metadata chỉ tốn Gas on-chain, cụ thể lấy theo trang xác nhận của ví.

## Các bước thao tác

### 1. Mở Quản lý token và kết nối ví

Mở trang: [https://ton.gtokentool.com/management](https://ton.gtokentool.com/management)

Nhấp 「Kết nối ví」ở góc phải trên, chọn Tonkeeper và xác nhận. Kết nối xong, trang liệt kê các Jetton mà ví đang giữ hoặc quản lý.

<figure><img src="../.gitbook/assets/ton-manage-list-2026-12.png" alt="Danh sách quản lý token"><figcaption><p>Quản lý token: danh sách, tìm kiếm và mở token</p></figcaption></figure>

### 2. Tìm token

* **Vào từ danh sách:** sau khi kết nối ví, tìm token trong 「Danh sách token」theo tên, ký hiệu hoặc số dư rồi nhấp để vào chi tiết.
* **Mở bằng địa chỉ:** dán địa chỉ hợp đồng chính của Jetton vào ô tìm kiếm, nhấp 「Mở」, không cần kết nối ví cũng xem được thông tin token.

### 3. Xem thông tin token

Trang chi tiết token hiển thị tên, ký hiệu, tổng cung, số địa chỉ nắm giữ, độ chính xác, địa chỉ quản trị viên và trạng thái metadata. Quản trị viên còn thấy các lối vào 「Mint thêm」, 「Sửa token」, 「Từ bỏ quyền sở hữu」; khối 「Ví của tôi」bên phải chuyển khoản được ngay.

<figure><img src="../.gitbook/assets/ton-manage-token-2026-12.png" alt="Trang chi tiết token"><figcaption><p>Khung đỏ: mint thêm, sửa token, từ bỏ quyền sở hữu</p></figcaption></figure>

### 4. Chuyển khoản

Trong thẻ 「Ví của tôi」bên phải điền:

* **Địa chỉ ví người nhận**: địa chỉ TON có nhiều dạng, nhất định phải kiểm tra địa chỉ đầy đủ;
* **Số lượng chuyển**: điền theo độ chính xác của token, trang sẽ hiển thị số dư khả dụng.

Nhấp 「Chuyển khoản」và xác nhận giao dịch trong Tonkeeper. Chuyển khoản chỉ thu Gas on-chain, nền tảng không thu thêm.

<figure><img src="../.gitbook/assets/ton-manage-transfer-2026-12.png" alt="Chuyển token"><figcaption><p>Khung đỏ: địa chỉ nhận và số lượng, xác nhận rồi nhấp 「Chuyển khoản」</p></figcaption></figure>

### 5. Thao tác của quản trị viên

Trang chi tiết token hiển thị lối vào theo quyền của ví hiện tại. Không phải quản trị viên thì không thấy mint thêm, sửa token và từ bỏ quyền sở hữu.

#### Mint thêm

Nhấp 「Mint thêm」ở phía trên, nhập số lượng muốn tăng, trang sẽ báo phí dịch vụ nền tảng 2 TON, Gas trả riêng. Nhấp 「Gửi」và xác nhận trong ví là tổng cung tăng lên.

<figure><img src="../.gitbook/assets/ton-manage-mint-2026-12.png" alt="Mint thêm token"><figcaption><p>Mint thêm: nhập số lượng, phí dịch vụ nền tảng 2 TON</p></figcaption></figure>

#### Cập nhật metadata

Nhấp 「Sửa token」để thay Logo, sửa tên đầy đủ, ký hiệu và mô tả. Chắc chắn đúng thì nhấp 「Lưu」và xác nhận giao dịch trong ví.

<figure><img src="../.gitbook/assets/ton-manage-edit-2026-12.png" alt="Sửa token"><figcaption><p>Sửa token: thay Logo, sửa tên/ký hiệu/mô tả</p></figcaption></figure>

#### Từ bỏ quyền sở hữu

Nhấp 「Từ bỏ quyền sở hữu」cạnh địa chỉ quản trị viên, cửa sổ sẽ liệt kê những việc không làm được sau khi từ bỏ: sửa Logo, mint thêm, sửa tên và mô tả. Xác nhận rồi nhấp 「Từ bỏ」, phí dịch vụ nền tảng 2 TON, Gas trả riêng, thao tác không thể đảo ngược.

<figure><img src="../.gitbook/assets/ton-manage-revoke-2026-12.png" alt="Từ bỏ quyền sở hữu"><figcaption><p>Từ bỏ quyền sở hữu: xác nhận xong không thể hoàn tác</p></figcaption></figure>

#### Đốt

Đốt sẽ giảm nguồn cung token, chỉ tốn Gas on-chain; hãy xác nhận đúng số lượng và hợp đồng token rồi mới ký.

## Kết quả và lưu ý

* Chuyển khoản hoặc thao tác thành công, số dư, tổng cung và trạng thái quản trị viên trên trang chi tiết token được cập nhật, cũng có thể đối chiếu giao dịch trên trình duyệt khối TON.
* Mint thêm và từ bỏ quyền sở hữu mỗi thao tác thu 2 TON phí dịch vụ nền tảng; các thao tác khác chỉ thu Gas on-chain, cụ thể lấy theo trang xác nhận của ví.
* Sau khi từ bỏ quyền sở hữu, quản trị viên hiển thị 「Đã từ bỏ quyền sở hữu」, sau đó không mint thêm, sửa thông tin hay lấy lại quyền được.
* Chuyển khoản, đốt và từ bỏ quyền sở hữu đều không thể hoàn tác, hãy kiểm tra địa chỉ, số lượng và hợp đồng token trước khi ký.

## Câu hỏi thường gặp

### Q: Trang quản lý không thấy token tôi đã tạo?

**A:** Trước tiên xem ví đang kết nối có phải ví đã tạo hoặc đang giữ token đó; cũng có thể dán địa chỉ hợp đồng chính của Jetton, nhấp 「Mở」để vào chi tiết.

### Q: Mint thêm và từ bỏ quyền sở hữu tốn bao nhiêu?

**A:** Mỗi thao tác thu 2 TON phí dịch vụ nền tảng, Gas on-chain trả riêng, lấy theo số tiền hiển thị ở trang xác nhận của ví.

### Q: Từ bỏ quyền sở hữu rồi còn sửa thông tin token được không?

**A:** Không. Từ bỏ quyền sở hữu là không thể đảo ngược, sau đó không mint thêm hay sửa tên, ký hiệu, mô tả, Logo được.

### Q: Chuyển khoản có thu phí dịch vụ nền tảng không?

**A:** Không, nền tảng chỉ thu Gas on-chain. Kiểm tra địa chỉ nhận và số lượng rồi xác nhận trong ví là xong.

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
