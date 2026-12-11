---
description: Tạo pool thanh khoản cho token TON trên STON.fi và đặt giá khởi điểm.
---

# Hướng dẫn tạo thanh khoản TON

Công cụ tạo thanh khoản dùng để tạo cặp giao dịch giữa TON và một Jetton trên STON.fi: chọn token, điền số lượng hai bên, tỷ lệ nạp lần đầu quyết định giá khởi điểm, xác nhận rồi ký trong ví là tạo được pool và nhận LP. Phù hợp cho lần mở bán đầu tiên sau khi phát hành token.

Phí dịch vụ nền tảng là **2 TON/thao tác ví**, Gas on-chain trả riêng; hỗ trợ kết nối ví, cũng hỗ trợ nhập private key hoặc cụm từ khôi phục để ký tại máy.

## Chuẩn bị

1. Ví Tonkeeper ([Hướng dẫn cài ví Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), hoặc private key/cụm từ khôi phục để nhập.
2. Trong ví có đủ TON và Jetton cần ghép cặp, giá trị hai bên chuẩn bị theo giá mở bán bạn dự kiến.
3. Địa chỉ hợp đồng chính của Jetton mục tiêu.
4. Phí dịch vụ nền tảng 2 TON/thao tác ví, Gas on-chain trả riêng; nhập nhiều ví thì tính theo số ví.

## Các bước thao tác

### 1. Mở trang tạo thanh khoản

Mở trang: [https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="Tạo thanh khoản"><figcaption><p>Trang tạo thanh khoản</p></figcaption></figure>

### 2. Chuẩn bị ví

* **Ví đã kết nối**: dùng thẳng ví đã kết nối ở góc phải trên, không cần điền private key;
* **Private key/cụm từ khôi phục**: nhập ở khu ví, khóa chỉ dùng để ký tại máy, không tải lên.

Nhập xong trang hiển thị địa chỉ ví và số dư TON.

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="Chuẩn bị ví"><figcaption><p>Kết nối ví hoặc nhập private key/cụm từ khôi phục bên dưới</p></figcaption></figure>

### 3. Chọn DEX

Trong 「Chọn DEX」xác nhận **STON.fi**. Hiện chỉ hỗ trợ STON.fi, các DEX khác đang được tích hợp.

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="Chọn DEX"><figcaption><p>Khung đỏ: chọn STON.fi</p></figcaption></figure>

### 4. Đặt Token A và Token B

* **Token A**: mặc định là TON gốc, điền số TON muốn đưa vào pool;
* **Token B**: tìm hoặc dán địa chỉ hợp đồng chính của Jetton, điền số token muốn đưa vào pool;
* Trang sẽ tính **giá khởi điểm dự kiến** và **LP dự kiến nhận được** theo số lượng hai bên.

Tỷ lệ nạp lần đầu chính là giá khởi điểm của pool. Ví dụ nạp 100 TON và 10,000 token thì giá khởi điểm là 1 TON = 100 token.

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="Đặt Token A/B"><figcaption><p>Khung đỏ: chọn Token B, rồi điền số lượng hai bên</p></figcaption></figure>

### 5. Kiểm tra trượt giá và phí

* **Trượt giá (%)**: mặc định 1%, LP dự kiến nhận được sẽ giảm theo tỷ lệ này, làm mức LP nhận tối thiểu;
* **Phí dịch vụ**: 2 TON mỗi thao tác ví, cộng Gas on-chain;
* Xác nhận số dư TON và Jetton trong ví đủ.

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="Trượt giá và phí"><figcaption><p>Khung đỏ: trượt giá; bên dưới là giải thích phí dịch vụ</p></figcaption></figure>

### 6. Tạo thanh khoản

Nhấp 「Tạo thanh khoản」và xác nhận giao dịch trong ví. Chờ lên chuỗi xong, pool sẽ xuất hiện trên STON.fi và LP vào ví của bạn.

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="Nút tạo thanh khoản"><figcaption><p>Khung đỏ: tạo thanh khoản; kết nối ví và điền đủ thông tin thì nút mới dùng được</p></figcaption></figure>

## Kết quả và lưu ý

* Ví xác nhận xong, trang hiển thị thông tin pool và số LP là tạo thành công; có thể đối chiếu trên STON.fi hoặc trình duyệt khối TON.
* Giá khởi điểm do tỷ lệ nạp lần đầu quyết định; sau khi tạo pool có thể thay đổi tỷ lệ bằng cách thêm/rút thanh khoản và giao dịch, nhưng không đổi giá trực tiếp được.
* Phí dịch vụ nền tảng 2 TON/thao tác ví, Gas on-chain trả riêng; nhập nhiều ví thì tính theo số ví.
* Trước khi tạo pool hãy xác nhận địa chỉ hợp đồng và số lượng token, sau khi tạo tài sản trong pool được khóa theo phần, muốn rút phải dùng thao tác rút thanh khoản.

## Câu hỏi thường gặp

### Q: Giá khởi điểm xác định thế nào?

**A:** Do tỷ lệ số lượng hai bên của lần nạp đầu. Nạp 100 TON và 10,000 token thì giá khởi điểm là 1 TON = 100 token.

### Q: Tạo pool tốn bao nhiêu?

**A:** Phí dịch vụ nền tảng 2 TON/thao tác ví, Gas on-chain trả riêng, lấy theo số tiền hiển thị ở trang xác nhận của ví.

### Q: Khác gì so với tạo pool trực tiếp trên STON.fi?

**A:** Ở đây việc chọn token, điền số lượng, tính giá khởi điểm và LP được gom vào một trang, đồng thời hỗ trợ nhập ví để làm hàng loạt; nền tảng thu 2 TON/thao tác ví. Làm trực tiếp trên STON.fi không mất khoản phí này nhưng nhiều bước hơn.

### Q: Tạo xong có đổi được giá khởi điểm không?

**A:** Không đổi trực tiếp được. Giá do tỷ lệ tài sản hai bên hiện tại của pool quyết định, sau đó chỉ thay đổi được tỷ lệ bằng cách thêm/rút thanh khoản và giao dịch.

### Q: Có hỗ trợ DEX khác không?

**A:** Hiện chỉ hỗ trợ STON.fi, các DEX khác đang được tích hợp.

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
