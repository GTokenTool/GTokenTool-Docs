---
description: "Tạo hoặc thêm thanh khoản trên Uniswap V2: đặt số lượng hai bên, approve và xác nhận."
---

# Hướng dẫn thêm / rút thanh khoản Uniswap V2

Uniswap V2 dùng mô hình AMM: nạp hai token theo tỷ lệ vào pool, nhận token LP và kiếm phí giao dịch. Token có chia thưởng, thuế chuyển khoản… thường phải thêm pool V2.

## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), đã chuyển sang Ethereum.
2. Trong ví có ETH trả Gas và hai token muốn thêm pool.
3. Địa chỉ hợp đồng token và coin bể gốc (ETH hoặc USDT…).
4. Xác định số lượng hai bên và giá khởi điểm.

## Các bước thao tác

### 1. Mở trang thêm pool Uniswap và kết nối ví

Mở: [https://app.uniswap.org/pool](https://app.uniswap.org/pool)

Nhấp 「Pool」rồi kết nối ví.

<figure><img src="../.gitbook/assets/en-solb-uniswap-pools-page.png" alt=""><figcaption><p>Mở trang pool</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-uniswap-choose-wallet.png" alt=""><figcaption><p>Kết nối ví</p></figcaption></figure>

### 2. Chọn pool V2

<figure><img src="../.gitbook/assets/en-solb-uniswap-select-v2.png" alt=""><figcaption><p>Chọn V2</p></figcaption></figure>

### 3. Tạo pool hoặc thêm thanh khoản V2

Mở trang V2 sẽ thấy thanh khoản đã thêm; chưa có thì hiển thị 「Không tìm thấy thanh khoản」.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-add.png" alt=""><figcaption><p>Tạo cặp hoặc thêm thanh khoản V2</p></figcaption></figure>

* **Tạo cặp**: tạo cặp giao dịch mới, chọn khi thêm pool lần đầu.
* **Nhập pool**: nhập pool đã có.
* **Thêm thanh khoản V2**: đã có pool thì tiếp tục thêm thanh khoản.

### 4. Chọn token và đặt tỷ lệ giá

Tìm token theo địa chỉ hợp đồng và ghép với ETH (hoặc coin bể gốc khác).

<figure><img src="../.gitbook/assets/en-solb-uniswap-token-address.png" alt=""><figcaption><p>Chọn token theo địa chỉ hợp đồng</p></figcaption></figure>

Nhập số lượng hai bên. Tỷ lệ quyết định giá khởi điểm.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-amounts.png" alt=""><figcaption><p>Nhập số lượng hai bên</p></figcaption></figure>

### 5. Approve và xác nhận

Nhấp 「Approve」và xác nhận approve trong ví; rồi nhấp 「Supply」và xác nhận thêm pool trong ví. Xong cả hai bước, token LP sẽ vào ví bạn.

## Kết quả và lưu ý

* Thêm pool thành công, bạn nhận token LP và kiếm phí cặp giao dịch theo phần.
* Lần đầu thêm pool cho một token cần approve; lần sau thêm cùng token thường không cần lặp lại.
* Rút pool lấy lại hai token theo tỷ lệ hiện tại, số lượng có thể khác lúc nạp, có thể phát sinh tổn thất tạm thời.
* Pool chưa tồn tại thì lần thêm đầu sẽ tạo cặp giao dịch; kiểm tra tỷ lệ và giá khởi điểm trước khi gửi.
* Mỗi bước đều mất Gas; kiểm tra số tiền và địa chỉ hợp đồng trong ví trước khi gửi.

## Câu hỏi thường gặp

### Q: Bể thanh khoản là gì?

**A:** Hai token khóa trong hợp đồng thông minh để người giao dịch mua bán; nhà cung cấp thanh khoản kiếm phí theo phần.

### Q: Uniswap V2 và V3 khác gì?

**A:** V2 dùng toàn dải giá, mọi token chuẩn đều thêm được; V3 dùng thanh khoản tập trung, chỉ phù hợp token chuẩn, token có cơ chế nên thêm V2.

### Q: Thêm pool xong tài sản thay đổi thế nào?

**A:** Hai token vào pool, bạn nhận token LP. Giá trị biến động theo giá; khi rút lấy lại hai bên theo tỷ lệ, có thể có tổn thất tạm thời.

### Q: Thanh khoản pool tính thế nào?

**A:** V2 dùng `x × y = k`. Tích dự trữ hai bên giữ hằng số; giao dịch làm thay đổi tỷ lệ và giá.

### Q: Thêm pool rồi có thoát bất cứ lúc nào không?

**A:** Được. Rút pool không mất phí nền tảng, chỉ trả Gas; rút hai token theo tỷ lệ hiện tại.
