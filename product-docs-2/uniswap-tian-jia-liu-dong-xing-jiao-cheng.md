---
description: "Thêm thanh khoản cho cặp token trên Uniswap V2"
---

# Hướng dẫn thêm thanh khoản Uniswap

Uniswap là sàn phi tập trung phổ biến nhất trên Ethereum. Bài này theo quy trình chuẩn Uniswap V2: ghép token với ETH (hoặc token khác) thành cặp giao dịch và thêm thanh khoản.

## Chuẩn bị

1. Một ví EVM (như MetaMask) và hai loại tài sản muốn thêm.
2. Trong ví có đủ ETH trả Gas.
3. Xác nhận địa chỉ hợp đồng token, tránh chọn nhầm coin giả trùng tên.
4. Trang thanh khoản Uniswap V2.

## Các bước thao tác

### 1. Mở trang tạo thanh khoản Uniswap, kết nối ví

[Nhấp vào trang thêm thanh khoản Uniswap](https://app.uniswap.org/positions/create/v2)

Mở xong nhấp góc phải trên để kết nối ví.

<figure><img src=".gitbook/assets/en-misc-uniswap-connect-modal.png" alt=""><figcaption><p>Mở Uniswap</p></figcaption></figure>

<figure><img src=".gitbook/assets/en-misc-uniswap-wallet-list.png" alt=""><figcaption><p>Kết nối ví</p></figcaption></figure>

### 2. Chọn V2

V2 là bản cũ của Uniswap, giao diện và thao tác đơn giản, phù hợp lần đầu thêm thanh khoản.

### 3. Nhập địa chỉ cặp giao dịch

Chọn hoặc dán địa chỉ hợp đồng hai token để tạo cặp cung cấp thanh khoản.

### 4. Nhập số lượng cần thêm

Điền số lượng hai token theo hướng dẫn; hệ thống tự tính bên còn lại theo tỷ lệ pool hiện tại.

### 5. Xem lại và tạo

Nhấp “Xem lại”, xác nhận đúng rồi nhấp “Tạo”, cuối cùng xác nhận giao dịch trong ví.

<figure><img src=".gitbook/assets/en-misc-uniswap-amounts.png" alt="" width="375"><figcaption><p>Nhập số lượng</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>Xác nhận trong ví</p></figcaption></figure>

## Kết quả và lưu ý

* Thêm thành công, bạn nhận LP Token và kiếm phí cặp giao dịch theo tỷ lệ.
* Lần đầu thêm thanh khoản cho một token thường cần approve một lần rồi mới xác nhận thêm.
* Khi rút, lấy lại hai token theo tỷ lệ hiện tại; số lượng có thể khác lúc nạp — đó là tổn thất tạm thời.
* Mỗi bước đều trả Gas; kiểm tra số tiền và địa chỉ hợp đồng trong ví trước khi gửi.

## Câu hỏi thường gặp

### Q: Thêm thanh khoản xong tài sản thay đổi thế nào?

**A:** Bạn nhận LP Token và kiếm phí giao dịch của cặp (thường 0.3%) theo tỷ lệ. Lợi nhuận tự tích lũy trong pool, rút ra lấy cùng lúc.

### Q: Vì sao nút thêm thanh khoản bị xám?

**A:** Có thể do:

* Chưa kết nối ví (như MetaMask).
* Số dư token không đủ.
* Chưa approve token cho hợp đồng.
* Số lượng nhập bằng 0 hoặc không hợp lệ.

### Q: Vì sao token rút ra ít hơn lúc nạp?

**A:** Có thể do tổn thất tạm thời hoặc giá token biến động. Nếu một token tăng mạnh, khi rút sẽ nhận nhiều token giảm giá hơn và ít token tăng giá hơn.

### Q: Thêm thanh khoản xong thoát bất cứ lúc nào được không?

**A:** Được, nhưng trả Gas. Khi thoát lấy lại hai token theo tỷ lệ hiện tại (có thể gồm lợi nhuận phí tích lũy).

### Q: Vì sao một token trong cặp hiển thị “-”?

**A:** Có thể là token mới hoặc thiếu thanh khoản. Cần thận trọng; pool loại này có thể rủi ro rất cao.
