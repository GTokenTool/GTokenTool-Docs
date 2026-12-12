---
description: "Cập nhật thông tin token trên Sui: sửa tên, ký hiệu và Logo ngay trên trang quản lý token."
---

# Hướng dẫn cập nhật thông tin token trên chuỗi Sui

Trang quản lý token Sui của GTokenTool có sẵn chức năng “Đổi thông tin”: mở “Quản lý token”, tìm hoặc chọn token rồi chuyển sang tab “Đổi thông tin”là sửa được tên, ký hiệu, Logo và mô tả, không cần vào trang khác. Có sửa được hay không phụ thuộc vào việc token còn giữ quyền sửa metadata hay không.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Trong ví có một ít SUI để trả Gas on-chain.
3. Ví hiện tại phải giữ quyền sửa metadata của token đó.

## Các bước thao tác

### 1. Mở Quản lý token và kết nối ví

Quản lý token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Kiểm tra ở góc phải trên xem mạng đang là “Mainnet”, nhấp “Kết nối ví”, nên dùng Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Kết nối ví ở góc phải trên"><figcaption><p>Kiểm tra Mainnet ở góc phải trên rồi nhấp “Kết nối ví”</p></figcaption></figure>

### 2. Tìm hoặc chọn token

Nhập địa chỉ token vào “Tìm token”rồi nhấp “Tìm”, hoặc nhấp thẳng token muốn sửa trong “Token của tôi”. Sau khi chọn, khu thông tin cơ bản hiển thị tên token, địa chỉ tạo, tổng cung và từng quyền.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Tìm hoặc chọn token"><figcaption><p>Tìm token hoặc chọn từ “Token của tôi”</p></figcaption></figure>

### 3. Chuyển sang “Đổi thông tin”

Nhấp tab “Đổi thông tin”ở phía trên trang. Nếu “Quyền sửa metadata”của token hiển thị là chưa giữ, tab này sẽ không xuất hiện và bạn không sửa được.

### 4. Sửa thông tin và xác nhận

Trong “Đổi thông tin”, sửa những nội dung cần cập nhật (tên, ký hiệu, Logo, mô tả…), kiểm tra rồi nhấp xác nhận, ký và trả Gas trong cửa sổ ví.

### 5. Xem kết quả

Giao dịch thành công, trang hiển thị mã giao dịch; nhấp vào mã để mở Suiscan xem kết quả cập nhật.

## Kết quả và lưu ý

* Trang hiển thị mã giao dịch và tra được trên Suiscan là cập nhật thành công.
* Sửa được hay không phụ thuộc vào quyền metadata của token; quyền đã từ bỏ hoặc chuyển đi thì trang không hiển thị “Đổi thông tin”.
* Tên, ký hiệu và các metadata khác được đồng bộ sang phần hiển thị của ví và trình duyệt khối, có thể phải làm mới bộ nhớ đệm mới thấy.
* Cần trả Gas on-chain, số cụ thể lấy theo thông báo trên trang.

## Câu hỏi thường gặp

### Q: Chỗ đổi thông tin nằm ở đâu?

**A:** Mở “Quản lý token”, chọn token rồi nhấp tab “Đổi thông tin”; nếu không thấy tab này nghĩa là ví hiện tại không giữ quyền sửa metadata.

### Q: Sửa được những thông tin nào?

**A:** Thường gồm tên, ký hiệu, Logo và mô tả; cụ thể lấy theo các trường sửa được trong biểu mẫu “Đổi thông tin”.

### Q: Sửa rồi mà ví chưa thay đổi?

**A:** Ví và trình duyệt có thể đang lưu biểu tượng hoặc tên cũ, chờ một lúc hoặc nhập lại token là sẽ cập nhật.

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
