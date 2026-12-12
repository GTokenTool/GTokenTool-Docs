---
description: "Thêm thanh khoản trên Uniswap V3 của Arbitrum: đặt phí, dải giá và xác nhận vị thế."
---

# Hướng dẫn thêm thanh khoản trên Arbitrum

Arbitrum là Layer 2 của Ethereum, Gas thấp hơn mạng chính. Uniswap trên Arbitrum triển khai V3; bài này dùng Uniswap V3 để thêm một vị thế thanh khoản tập trung.

## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), đã chuyển sang Arbitrum One.
2. Trong ví có ETH trả Gas trên Arbitrum và hai token muốn thêm pool.
3. Xác định cặp giao dịch, mức phí và dải giá.
4. Token có chia thưởng, thuế chuyển khoản… không thêm pool Uniswap V3, hãy dùng SushiSwap V2.

## Các bước thao tác

### 1. Kết nối ví và mở pool V3

Mở [trang swap Uniswap](https://app.uniswap.org/swap?chain=arbitrum), chuyển mạng ví sang Arbitrum, kết nối ví rồi mở trang pool V3.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-swap-page.png" alt=""><figcaption><p>Kết nối mạng Arbitrum</p></figcaption></figure>

### 2. Tạo vị thế mới

Nhấp “New Position”, chọn hai token muốn cung cấp thanh khoản.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-create-pair.png" alt=""><figcaption><p>Tạo vị thế mới</p></figcaption></figure>

### 3. Điền dải giá

Đặt Min Price và Max Price. Dải càng hẹp hiệu quả vốn càng cao nhưng giá càng dễ ra khỏi dải.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-price-range.png" alt=""><figcaption><p>Đặt dải giá</p></figcaption></figure>

### 4. Chọn mức phí

0.05% phù hợp cặp stablecoin, 0.3% phù hợp tài sản thông thường, 1% phù hợp tài sản ít phổ biến.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-fee-tier.png" alt=""><figcaption><p>Chọn mức phí</p></figcaption></figure>

### 5. Nhập số lượng hai bên

Điền số lượng hai token theo hướng dẫn trên trang, xác nhận tỷ lệ và thông tin vị thế dự kiến.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-deposit-amounts.png" alt=""><figcaption><p>Nhập số lượng</p></figcaption></figure>

### 6. Approve và gửi

Lần đầu dùng một token cần approve trước, sau đó xác nhận thêm trong ví. Thành công thì NFT vị thế hiển thị trên trang pool.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-review-deposit.png" alt=""><figcaption><p>Xác nhận thêm</p></figcaption></figure>

Rút thanh khoản thực hiện trong phần quản lý vị thế trên cùng trang pool.

## Kết quả và lưu ý

* Trên Arbitrum, Uniswap chỉ có V3, không có V2; cần cơ chế V2 thì dùng SushiSwap V2.
* Vị thế V3 là NFT; giá ra khỏi dải sẽ ngừng kiếm phí, có thể chỉ còn một bên tài sản.
* Token có chia thưởng, thuế chuyển khoản… không thêm V3, có thể không hoạt động đúng.
* Thêm pool, approve, rút pool đều trả Gas trên Arbitrum; kiểm tra mạng và địa chỉ hợp đồng trước khi gửi.

## Câu hỏi thường gặp

### Q: Vì sao Arbitrum không có Uniswap V2?

**A:** Uniswap chỉ triển khai V3 trên Arbitrum. Cần cách thêm pool V2 thì dùng DEX hỗ trợ V2 như SushiSwap V2.

### Q: Đặt dải giá thế nào?

**A:** Đặt theo nhận định giá của bạn. Dải càng hẹp hiệu quả vốn càng cao nhưng ra khỏi dải là ngừng kiếm phí; dải càng rộng càng nhàn nhưng hiệu quả vốn thấp.

### Q: Rút pool xong NFT còn không?

**A:** NFT vị thế V3 có thể vẫn còn nhưng hiển thị không hoạt động, không sinh phí nữa.

### Q: Token chia thưởng thêm được không?

**A:** Không khuyến nghị. Uniswap V3 chỉ phù hợp token chuẩn; token có cơ chế nên dùng pool V2.
