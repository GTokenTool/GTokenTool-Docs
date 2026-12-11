---
description: "Tạo pool thanh khoản Cetus trên Sui: chọn cặp token, giá khởi điểm và số lượng thêm vào pool."
---

# Hướng dẫn tạo pool ổn định Cetus trên chuỗi Sui

Công cụ tạo thanh khoản của GTokenTool giúp tạo pool thanh khoản cho token trên Cetus: kết nối ví, chọn đồng cơ sở và đồng định giá, điền giá khởi điểm và số lượng thêm vào pool, xác nhận rồi ký trong ví là hoàn tất việc tạo pool và bơm thanh khoản.

Phí dịch vụ nền tảng là **1 SUI / lệnh**, phí tạo pool của Cetus và Gas on-chain trả riêng.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Trong ví có **hai loại token** (đồng cơ sở và đồng định giá) cùng đủ SUI.
3. Kiểm tra số dư cả hai token đều đủ, nếu không sẽ thêm thất bại.

## Các bước thao tác

### 1. Mở trang tạo thanh khoản và kết nối ví

Tạo thanh khoản: [https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

Kiểm tra ở góc phải trên xem mạng đang là 「Mainnet」, nhấp 「Kết nối ví」, nên dùng Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Kết nối ví ở góc phải trên"><figcaption><p>Kiểm tra Mainnet ở góc phải trên rồi nhấp 「Kết nối ví」</p></figcaption></figure>

### 2. Chọn đồng cơ sở và đồng định giá

* **Đồng cơ sở**: chọn token bạn phát hành hoặc muốn thêm vào pool (sau khi kết nối ví, chọn trong danh sách token của ví);
* **Đồng định giá**: nhấp vào ô chọn đồng định giá, chọn SUI, USDC hoặc USDT.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-pair.png" alt="Chọn cặp token"><figcaption><p>Cặp token: đồng cơ sở và đồng định giá</p></figcaption></figure>

### 3. Đặt giá khởi điểm

「Giá mở bán」là số đồng định giá tương ứng với 1 đồng cơ sở, ví dụ điền `0.001` nghĩa là 1 đồng cơ sở được định giá 0.001 đồng định giá.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-price.png" alt="Đặt giá khởi điểm"><figcaption><p>Giá mở bán: số đồng định giá cho 1 đồng cơ sở</p></figcaption></figure>

### 4. Điền số lượng thêm vào pool

Điền số lượng đồng định giá, số lượng đồng cơ sở sẽ được tính tự động theo giá khởi điểm; cũng có thể dùng tỷ lệ nhanh 20% / 50% / 80% / 100%.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-amounts.png" alt="Điền số lượng thêm vào pool"><figcaption><p>Số lượng thêm vào pool: điền đồng định giá, đồng cơ sở tự tính</p></figcaption></figure>

### 5. Nhấp 「Tạo」và ký

Kiểm tra cặp token, giá khởi điểm, số lượng và 「Phí 1 SUI」hiển thị trên trang, nhấp nút tạo, xác nhận giao dịch trong ví và thanh toán phí tạo pool.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-create.png" alt="Tạo và phí"><figcaption><p>Kiểm tra phí 1 SUI, nhấp nút và ký trong ví</p></figcaption></figure>

## Kết quả và lưu ý

* Trang hiển thị mã giao dịch và tìm được pool trên Suiscan / Cetus là tạo pool thành công.
* Giá khởi điểm quyết định giá mở bán của pool, hãy kiểm tra trước khi gửi; sau khi tạo, giá do giao dịch trong pool quyết định.
* Cần đủ số dư ở cả hai token, thiếu một loại là thất bại.
* Phí dịch vụ nền tảng là **1 SUI / lệnh**, phí tạo pool của Cetus và Gas on-chain trả riêng, lấy theo thông báo trên trang.

## Câu hỏi thường gặp

### Q: Công cụ tạo loại pool nào?

**A:** Công cụ tạo pool thanh khoản trên Cetus; trang sẽ hiển thị mức phí hiện tại và các cặp token được hỗ trợ.

### Q: Giá khởi điểm điền thế nào?

**A:** Điền số đồng định giá tương ứng với 1 đồng cơ sở. Ví dụ 1 đồng cơ sở định giá 0.01 USDT thì điền 0.01.

### Q: Tạo pool thất bại thì làm gì?

**A:** Thường là do một trong hai token thiếu số dư, giá khởi điểm bất thường hoặc mạng tắc nghẽn; nạp đủ số dư, kiểm tra tham số rồi thử lại.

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
