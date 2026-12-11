---
description: "Tạo ví Sui hàng loạt: địa chỉ và private key được tạo ngay trên máy, xuất Excel để sao lưu."
---

# Hướng dẫn tạo ví hàng loạt trên chuỗi Sui

Tạo thủ công nhiều ví Sui rất mất thời gian, nhất là khâu sao lưu cụm từ khôi phục. Công cụ tạo ví hàng loạt của GTokenTool chỉ cần nhập số lượng là tạo địa chỉ và private key ngay trên trình duyệt, rồi xuất ra bảng Excel để nhập vào công cụ chuyển khoản hàng loạt hay bot vốn hóa.

Toàn bộ quá trình diễn ra trên máy bạn, không đi qua máy chủ và không thu phí.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Một máy tính đáng tin cậy, nên ngắt mạng trước khi tạo.
2. Dùng trình duyệt phổ biến như Chrome, Edge để mở [https://sui.gtokentool.com](https://sui.gtokentool.com/).
3. Công cụ này không cần kết nối ví và không tốn SUI.
4. Tạo xong phải xuất Excel và sao lưu private key ngoại tuyến ngay; tải lại trang thì các ví chưa xuất sẽ không khôi phục được.

## Các bước thao tác

### 1. Mở trang tạo ví hàng loạt

Mở: [https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-form.png" alt="Trang tạo ví hàng loạt"><figcaption><p>Trang tạo ví hàng loạt: nhập số lượng</p></figcaption></figure>

### 2. Nhập số lượng và tạo ví

Điền số ví cần tạo rồi nhấp 「Tạo ví」. Trình duyệt tạo địa chỉ và private key ngay trên máy và hiển thị trong bảng bên dưới.

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-generated.png" alt="Kết quả tạo ví"><figcaption><p>Tạo ví: danh sách địa chỉ và private key</p></figcaption></figure>

### 3. Xuất Excel và sao lưu

Nhấp 「Xuất Excel」để lưu địa chỉ và private key về máy. Nên sao lưu ngoại tuyến, không tải lên ổ đám mây hay công cụ chat.

## Kết quả và lưu ý

* Tạo ví hàng loạt là tính năng cộng đồng, **không thu phí**.
* Private key chỉ dùng để tạo và nhập về sau, quá trình tạo diễn ra trên trình duyệt, nền tảng không lưu.
* Ví tạo ra nên dùng như ví tạm, đừng cất tài sản chính.
* Tải lại hoặc đóng trang thì các ví chưa xuất không khôi phục được, nhất định phải xuất sao lưu trước.
* Nhập vào công cụ chuyển khoản hàng loạt, bot vốn hóa… nên thử với số lượng nhỏ trước.

## Câu hỏi thường gặp

### Q: Ví có được tạo ngay trên máy không?

**A:** Có. Địa chỉ và private key do trình duyệt tạo tại máy, không đi qua máy chủ. Vẫn nên ngắt mạng khi thao tác và dùng thiết bị đáng tin cậy.

### Q: Private key xuất ra ở định dạng nào?

**A:** Bảng gồm hai cột địa chỉ ví và private key Base64, nhập thẳng vào các công cụ hàng loạt của nền tảng được.

### Q: Tạo ví hàng loạt có an toàn không?

**A:** Quá trình tạo diễn ra tại máy, nền tảng không lưu private key; rủi ro chủ yếu đến từ môi trường thiết bị và việc bảo quản private key. Hãy dùng thiết bị riêng, xuất và lưu ngoại tuyến kịp thời, không chụp màn hình hay chuyển tiếp private key.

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
