---
description: Từng bước phát hành token trên TON bằng một cú nhấp
---

# Hướng dẫn phát hành token TON một cú nhấp

**Công cụ phát hành token TON một cú nhấp** là công cụ phát hành tài sản hiệu quả dành cho bên dự án và nhà phát triển, giúp tạo token cá nhân hóa trên chuỗi TON cực nhanh. Với **không cần viết code, xác nhận on-chain nhanh và an toàn, tuân thủ**, công cụ cho phép tùy chỉnh tham số token và triển khai hợp đồng bằng một cú nhấp.

Trên trang TON của GTokenTool, điền tên, ký hiệu, độ chính xác, số lượng mint ban đầu, mô tả và Logo, kết nối ví và ký giao dịch triển khai là phát hành được token Jetton trên TON, không cần viết code.

## Video hướng dẫn

{% embed url="https://youtu.be/O-lJQJFjF0A" %}

## Chuẩn bị

1. Ví Tonkeeper ([Hướng dẫn cài ví Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Phí dịch vụ nền tảng là **5 TON**; Gas on-chain trả riêng, lấy theo số tiền hiển thị ở trang xác nhận của ví. Trong ví cần có 5 TON phí dịch vụ và để thêm một ít Gas.
3. Logo token: ảnh không quá 1M, nên dùng PNG 256×256 nền trong suốt; cũng có thể dùng trực tiếp link ảnh.
4. Thông tin token: tên đầy đủ, ký hiệu, độ chính xác (mặc định 9), số lượng mint ban đầu, mô tả (không bắt buộc).
5. Mặc định dùng mainnet TON; muốn testnet thì thêm `?testnet` vào sau địa chỉ.

## Các bước thao tác

### 1. Kết nối ví

Mở trang phát hành [https://ton.gtokentool.com/create](https://ton.gtokentool.com/create), nhấp “Kết nối ví”ở góc phải trên.

Trong cửa sổ hiện ra chọn **Wallets**, rồi chọn **Tonkeeper**, quay lại ví để xác nhận kết nối.

<figure><img src="../.gitbook/assets/en-ton2-connect-wallet.png" alt=""><figcaption><p>Nhấp “Kết nối ví”ở góc phải trên</p></figcaption></figure>

### 2. Điền thông tin token

**Logo:** nhấp “Tải ảnh lên”để chọn ảnh trong máy (tối đa 1M), hoặc dán thẳng link ảnh vào ô nhập. Nên dùng PNG 256×256 nền trong suốt.

**Tên đầy đủ của token:** tên token, ví dụ `GToken ví dụ`, được phép có dấu cách, thường 1–3 từ.

**Ký hiệu token:** ký hiệu hiển thị ở số dư trong ví, ví dụ `GTD`, thường 3–5 chữ in hoa.

**Độ chính xác:** số chữ số thập phân, mặc định 9, cũng là độ chính xác mặc định của TON.

**Số lượng token tạo ra:** số token mint một lần khi triển khai và gửi về ví tạo, hỗ trợ số thập phân.

**Mô tả:** không bắt buộc, một câu giới thiệu dự án.

<figure><img src="../.gitbook/assets/en-ton2-create-form.png" alt=""><figcaption><p>Điền thông tin token</p></figcaption></figure>

### 3. Kiểm tra phí và triển khai

Khối “Chi tiết phí”ở cuối trang liệt kê phí dịch vụ nền tảng **5 TON**, Gas on-chain lấy theo số tiền hiển thị ở trang xác nhận của ví.

Chắc chắn thông tin đúng thì nhấp “Triển khai”, xác nhận giao dịch trong Tonkeeper và thanh toán phí, chờ lên chuỗi. (Tiêu đề cửa sổ ví có thể hiển thị là Keeper, đó là cùng một ví; khi chưa kết nối ví, nút sẽ hiển thị “Kết nối ví”, kết nối xong mới chuyển thành “Triển khai”.)

<figure><img src="../.gitbook/assets/en-ton3-create-deploy.png" alt=""><figcaption><p>Xác nhận giao dịch trong ví</p></figcaption></figure>

### 4. Sau khi triển khai

Triển khai thành công sẽ tự chuyển sang trang chi tiết token, ở đó xem được địa chỉ hợp đồng, người giữ và thông tin token.

* Cần mint thêm, sửa tên/ký hiệu/mô tả hay từ bỏ quyền quản trị thì thao tác ở “Quản lý token”.
* Token mới không tự xuất hiện trong danh sách tài sản của Tonkeeper, có thể bật hiển thị thủ công trong “Cài đặt token”của ví.

## Kết quả và lưu ý

* Trang chuyển sang trang chi tiết token và tra được địa chỉ hợp đồng trên trình duyệt khối TON là triển khai xong.
* Phí dịch vụ nền tảng 5 TON, Gas on-chain trả riêng; số cụ thể lấy theo trang xác nhận của ví.
* Ví tạo là quản trị viên token, có thể sửa tên, ký hiệu, mô tả, Logo và mint thêm; khi chắc chắn không sửa nữa có thể từ bỏ quyền quản trị (phí dịch vụ nền tảng 2 TON, Gas trả riêng, thao tác không thể đảo ngược).

## Câu hỏi thường gặp

### Q: Lỗi 503 nghĩa là gì?

**A:** Kết nối mạng không ổn định, tải lại trang rồi thử lại.

### Q: Vì sao tôi không thấy token trong ví Tonkeeper?

**A:** Trước tiên kiểm tra địa chỉ ví có đúng không – địa chỉ TON có nhiều dạng, phải chuyển sang đúng địa chỉ đã dùng để phát hành; sau đó xem trong “Cài đặt token”của ví đã bật hiển thị token đó chưa.

### Q: Ví phát hành cần chuẩn bị bao nhiêu TON?

**A:** Phí dịch vụ nền tảng 5 TON, Gas on-chain trả riêng. Trong ví cần có 5 TON phí dịch vụ và để thêm một ít Gas.

### Q: Tên và ký hiệu token có giới hạn ký tự không?

**A:** Cứ điền theo hướng dẫn trên trang: tên đầy đủ thường 1–3 từ, ký hiệu thường 3–5 chữ in hoa.

### Q: Triển khai xong có sửa được thông tin token không?

**A:** Được. Ví tạo là quản trị viên token, có thể sửa tên, ký hiệu, mô tả và Logo ở “Quản lý token”, cũng mint thêm được; khi chắc chắn không sửa nữa có thể từ bỏ quyền quản trị (phí dịch vụ nền tảng 2 TON, Gas trả riêng, thao tác không thể đảo ngược).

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
