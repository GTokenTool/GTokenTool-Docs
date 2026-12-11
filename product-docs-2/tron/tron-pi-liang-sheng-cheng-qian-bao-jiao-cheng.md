# Hướng dẫn tạo ví Tron hàng loạt

Công cụ tạo ví hàng loạt của GTokenTool dùng để tạo nhiều địa chỉ và private key TRON một lần: điền số lượng, nhấp 「Tạo」, cặp khóa được tạo ngay trên trình duyệt, bảng liệt kê địa chỉ và private key, có thể xuất cả bảng ra XLSX. Phù hợp để chuẩn bị ví phụ trước khi gửi hàng loạt hoặc thu gom hàng loạt.

Số lượng mỗi lần không giới hạn; càng nhiều thì tạo càng lâu. Ví mới có số dư ban đầu **0 TRX, 0 năng lượng**, phải nạp TRX vào mới phát được giao dịch.

## Chuẩn bị

1. Nên ngắt mạng trước rồi mới tạo ví, giảm rủi ro lộ private key trong môi trường có mạng.
2. Xác định số lượng cần tạo, mỗi lần không giới hạn; càng nhiều càng lâu, trang bị đơ thì nên chia nhiều lần.
3. Chuẩn bị nơi lưu ngoại tuyến (USB, máy tính không nối mạng…), tệp xuất là văn bản rõ.
4. Hiểu rằng tệp xuất chính là quyền kiểm soát ví: ai có tệp là dùng được tài sản trong các địa chỉ đó.

## Các bước thao tác

### 1. Mở trang tạo ví hàng loạt

Mở trang: [https://tron.gtokentool.com/wallet](https://tron.gtokentool.com/wallet)

Trang không cần kết nối ví, chỉ cần điền số lượng là tạo được.

<figure><img src="../.gitbook/assets/en-tron2-wallet-page.png" alt="Tạo ví hàng loạt"><figcaption><p>Tạo ví hàng loạt</p></figcaption></figure>

### 2. Điền số lượng cần tạo

Trong 「Số lượng ví cần tạo」điền số ví muốn tạo, mỗi lần không giới hạn.

### 3. Nhấp tạo

Nhấp 「Tạo」, cặp khóa được tạo trong trang bằng số ngẫu nhiên cục bộ, đi theo đúng đường secp256k1 như TronWeb, không tải lên máy chủ. Trong lúc tạo sẽ hiển thị 「Đang tạo… x / tổng」và thanh tiến độ; số lượng lớn có thể nhấp 「Dừng」bất cứ lúc nào, các ví đã tạo vẫn được giữ. Tạo xong, bảng sẽ liệt kê địa chỉ và private key của từng ví.

<figure><img src="../.gitbook/assets/en-tron2-wallet-result.png" alt="Kết quả tạo ví"><figcaption><p>Kết quả tạo ví (private key trong ảnh đã được che)</p></figcaption></figure>

### 4. Xuất hoặc sao chép

* **Tải về**: nhấp 「Tải về」để xuất toàn bộ kết quả ra XLSX, gồm hai cột địa chỉ và private key.
* **Sao chép một địa chỉ**: nhấp vào ô địa chỉ của một dòng để chỉ sao chép địa chỉ đó.

### 5. Lưu ngoại tuyến

Nội dung xuất là văn bản rõ, hãy bảo quản như tiền mặt: để trong thiết bị ngoại tuyến, không gửi qua ứng dụng chat hay ổ đám mây; chỉ nhập vào công cụ những ví dùng ngay.

{% hint style="warning" %}
Máy chủ không lưu bất kỳ thông tin nào liên quan đến các ví này. Tệp xuất bị mất hoặc lộ đều không lấy lại hay thu hồi được, nhất định phải sao lưu trước khi dùng.
{% endhint %}

## Kết quả và lưu ý

* Địa chỉ và private key đều được tạo trong trình duyệt của bạn, nền tảng không nhận private key.
* Tệp XLSX xuất ra là văn bản rõ, gồm hai cột địa chỉ và private key; có tệp là nắm tài sản trong các địa chỉ đó.
* Ví mới ban đầu 0 TRX, 0 năng lượng, phải nạp TRX vào mới chuyển khoản hay trả phí dịch vụ được.
* Mỗi lần không giới hạn; càng nhiều càng chậm và tốn bộ nhớ, trang đơ thì nên chia nhiều lần.
* Trong lúc tạo có hiển thị tiến độ, dừng được bất cứ lúc nào; ví đã tạo vẫn được giữ và tiếp tục xuất được.
* Nên ngắt mạng khi tạo và lưu ngoại tuyến ngay sau đó.

## Câu hỏi thường gặp

### Q: Ví tạo ra có thật thuộc về tôi không?

**A:** Có. Cặp khóa được tạo trong trình duyệt của bạn và không bao giờ gửi ra ngoài; ai có tệp xuất là nắm tài sản trong các địa chỉ đó.

### Q: Mất tệp xuất có lấy lại được không?

**A:** Không. Máy chủ không lưu bất kỳ thông tin nào về các ví này, mất tệp là coi như mất ví.

### Q: Ví mới có sẵn số dư không?

**A:** Không. Ví mới tạo có 0 TRX, 0 năng lượng, cần nạp TRX trước mới phát được giao dịch.

### Q: Một lần tạo được bao nhiêu ví?

**A:** Mỗi lần không giới hạn. Càng nhiều càng chậm và tốn bộ nhớ; trang đơ thì nên chia nhiều lần.

### Q: Private key có bị tải lên máy chủ không?

**A:** Không. Cặp khóa được tạo ngay trên trang, máy chủ của nền tảng không tham gia và không lưu private key.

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
