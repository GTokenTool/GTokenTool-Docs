---
description: "Phát hành pre-sale giá cố định, hỗ trợ chuyển khoản là mint, hoặc chỉ ví AI độc quyền của Binance tham gia."
---

# Tạo pre-sale (rune / inscription)

Pre-sale (thường gọi rune, inscription) là cách phát hành 「chuyển khoản là mint」: người dùng chuyển một khoản coin gốc cho địa chỉ hợp đồng, hợp đồng lập tức phát token theo 「đơn giá × số phần」, không cần approve, không chờ lệnh thứ hai.

Công cụ pre-sale của GTokenTool biến quy trình thành một biểu mẫu: điền địa chỉ token, đơn giá, số lượng mỗi phần và địa chỉ nhận là triển khai được. Hỗ trợ **pre-sale thường** và **AI độc quyền Binance**, có thể đặt tổng số mint và hạn mức mỗi địa chỉ.

Hai cách tham gia: **pre-sale thường** mọi ví đều tham gia; **AI độc quyền Binance** chỉ nhận ví có Binance Agent ID, trang chỉ cung cấp lệnh để dán cho AI Binance; hiện chỉ hỗ trợ mạng chính và testnet BNB Chain.

## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), trong ví có ít coin gốc trả phí triển khai và Gas.
2. Token ERC-20 dùng để phát hành, ví tạo giữ đủ lượng:
   * Pre-sale phát token theo số phần người dùng mint; ví tạo cần approve token cho hợp đồng sắp triển khai.
   * Nên chuẩn bị theo 「tổng số mint × số lượng mỗi phần」; không đặt tổng thì ít nhất đủ lượng thực bán.
3. Giao dịch token phải tắt. Nếu không, người dùng có thể thêm pool token pre-sale để arbitrage rồi quay lại tham gia.
4. Quyền sở hữu token không được mất, nếu không hợp đồng có thể không phát được.

## Các bước thao tác

### 1. Kết nối ví và chọn mạng

Mở [https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56), kết nối ví góc phải trên. Mạng đầu trang là chuỗi dùng cho lần triển khai này; đổi mạng thì phí dịch vụ và tính năng khả dụng thay đổi theo.

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Điền tham số pre-sale</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Chọn AI độc quyền Binance</p></figcaption></figure>

### 2. Điền tham số pre-sale

Ví dụ trên BNB Chain, điền:

* **Địa chỉ token (định giá BNB)**: địa chỉ hợp đồng ERC-20 cần phát hành. Điền vào trang tự đọc tên, ký hiệu, độ chính xác.
* **Đơn giá**: người dùng trả bao nhiêu BNB cho một phần.
* **Số lượng mỗi phần**: một phần gồm bao nhiêu token. Quy đổi theo độ chính xác; ví dụ độ chính xác 18, điền `10000` là một phần 10,000 token.
* **Địa chỉ nhận**: BNB người dùng trả khi mint vào địa chỉ này theo thời gian thực.

### 3. Cài đặt nâng cao (tùy chọn)

Mở 「Nâng cao: đặt tổng số mint và hạn mức mỗi địa chỉ」để giới hạn:

* **Tổng số mint (phần)**: tổng cộng mint được bao nhiêu phần.
* **Hạn mức mỗi địa chỉ (phần)**: mỗi địa chỉ mint tối đa bao nhiêu phần, chống một địa chỉ mua hết.

<figure><img src="../.gitbook/assets/en-mx-runes-advanced.png" alt=""><figcaption><p>Đặt tổng lượng và hạn mức mỗi địa chỉ</p></figcaption></figure>

### 4. Kiểm tra phí và tạo

Cuối trang hiển thị:

* **Phí triển khai**: tính theo chuỗi hiện tại, lấy theo hiển thị trên trang.
* **Phí nền tảng**: thu 2% doanh số pre-sale.
* **Số token cần chuẩn bị**: tính theo tổng lượng và số mỗi phần hiện tại.

Xác nhận đúng rồi nhấp `Xác nhận tạo`, trả phí triển khai và Gas trong ví. Triển khai xong pre-sale mở mint ngay.

<figure><img src="../.gitbook/assets/en-mx2-runes-submit.png" alt=""><figcaption><p>Kiểm tra phí triển khai rồi gửi, xác nhận trong ví</p></figcaption></figure>

## Kết quả và lưu ý

* Mỗi pre-sale có trang chi tiết riêng, gửi link trực tiếp cho người dùng tham gia.
* Trong [Pre-sale của tôi](https://www.gtokentool.com/createInscription/list?chainId=56) xem tiến độ bán, `Đóng mint` hoặc `Mở mint` bất cứ lúc nào. Đóng xong không nhận mint mới, token đã phát không ảnh hưởng.
* Mọi dự án xuất hiện trong [Danh sách pre-sale](https://www.gtokentool.com/fwlist), người dùng tìm theo địa chỉ token.

<figure><img src="../.gitbook/assets/en-mx-runes-mine.png" alt=""><figcaption><p>Quản lý trạng thái mint trong 「Pre-sale của tôi」</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-list.png" alt=""><figcaption><p>Danh sách pre-sale</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-detail.png" alt=""><figcaption><p>Trang chi tiết người dùng thấy</p></figcaption></figure>

## Câu hỏi thường gặp

### Q: Pre-sale, rune, inscription có phải một thứ không?

**A:** Trên nền tảng là cùng một loại sản phẩm: đơn giá cố định, chuyển khoản là mint. Trang gọi 「pre-sale」, người dùng cũ gọi 「rune」hoặc 「inscription」.

### Q: Tiền người dùng trả có qua nền tảng không?

**A:** Không. Coin gốc người dùng trả khi mint vào thẳng địa chỉ nhận bạn điền; nền tảng chỉ thu 2% doanh số.

### Q: Tạo xong sửa được đơn giá, số mỗi phần hay tổng lượng không?

**A:** Không. Các tham số ghi trong hợp đồng, tạo xong chỉ bật/tắt mint. Muốn đổi phải tạo pre-sale mới.

### Q: Vì sao nhất định phải tắt giao dịch token?

**A:** Hợp đồng pre-sale phát token theo đơn giá cố định. Token đã giao dịch trong pool thì người dùng mua pool rồi tham gia, hoặc bán token vừa nhận về pool để arbitrage, giá pre-sale mất ý nghĩa.

### Q: Pre-sale thường và AI độc quyền Binance khác gì?

**A:** Pre-sale thường mọi ví chuyển khoản trực tiếp tham gia; AI độc quyền ở tầng hợp đồng chỉ nhận ví có Binance Agent ID, trang chỉ cung cấp lệnh dán cho AI Binance, không hiện nút mint trực tiếp.

### Q: Tạo thất bại thường do đâu?

**A:** Thường do ví thiếu coin gốc trả phí triển khai, thiếu số dư hoặc approve token, token vẫn giao dịch được, hoặc địa chỉ điền không phải hợp đồng ERC-20. Trang liệt kê lý do trước khi gửi.
