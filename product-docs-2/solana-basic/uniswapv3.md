---
description: "Thêm hoặc rút vị thế trong thanh khoản tập trung Uniswap V3, đặt phí và dải giá."
---

# Hướng dẫn thêm / rút thanh khoản Uniswap V3

Uniswap V3 dùng 「thanh khoản tập trung」: bạn chỉ cung cấp thanh khoản trong một dải giá, hiệu quả vốn cao hơn V2, nhưng khi giá ra khỏi dải sẽ ngừng kiếm phí. Token có chia thưởng, thuế chuyển khoản… chỉ thêm được V2, không thêm V3.

## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), đã chuyển sang mạng tương ứng.
2. Trong ví có coin gốc trả Gas và hai token muốn thêm pool.
3. Xác định cặp giao dịch, mức phí và dải giá.
4. Token có cơ chế (chia thưởng, thuế chuyển khoản…) không nên thêm pool V3.

## Các bước thao tác

### 1. Mở pool, tạo vị thế mới

Nhấp 「Pool」→「+ New Position」, chọn hai token.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-position.png" alt=""><figcaption><p>Tạo vị thế V3</p></figcaption></figure>

### 2. Chọn mức phí

0.05% phù hợp cặp stablecoin, 0.3% phù hợp tài sản thông thường, 1% phù hợp tài sản ít phổ biến. Phí càng cao, thu nhập mỗi lệnh càng lớn nhưng khớp lệnh có thể ít hơn.

### 3. Đặt dải giá

Min Price là giá thấp nhất, Max Price là giá cao nhất, Current Price là giá khớp hiện tại. Dải càng hẹp hiệu quả vốn càng cao, nhưng càng dễ ra khỏi dải và ngừng kiếm phí.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-price-range.png" alt=""><figcaption><p>Đặt dải giá</p></figcaption></figure>

### 4. Nhập số lượng và approve

Lần đầu cung cấp thanh khoản cho một coin cần approve trước. Ví dụ USDT, nhấp 「Approve USDT」, approve xong mới nhấp 「Add」.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-deposit-amounts.png" alt=""><figcaption><p>Approve và nhập số lượng</p></figcaption></figure>

### 5. Xác nhận thêm

Nhấp 「Add」lần nữa để xác nhận, chờ giao dịch lên chuỗi. Thành công thì thấy vị thế trên trang pool.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-review.png" alt=""><figcaption><p>Xác nhận thêm thanh khoản</p></figcaption></figure>

### 6. Xem chứng chỉ vị thế

Nhấp 「In range」để xem NFT đại diện vị thế. NFT hiển thị cặp giao dịch, mức phí, ID và dải giá.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-position-nft.png" alt=""><figcaption><p>NFT vị thế V3</p></figcaption></figure>

### 7. Rút thanh khoản

Trên trang pool nhấp 「Remove Liquidity」, nhập số lượng muốn rút; rút hết nhấp `Max`, rồi nhấp 「Remove」.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-modal.png" alt=""><figcaption><p>Rút thanh khoản</p></figcaption></figure>

Xác nhận lần nữa và chờ lên chuỗi. Sau khi rút, NFT vị thế vẫn có thể còn nhưng trên Uniswap sẽ hiển thị Inactive (không hoạt động).

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-review.png" alt=""><figcaption><p>Xác nhận rút</p></figcaption></figure>

## Kết quả và lưu ý

* Vị thế V3 là một NFT đại diện thanh khoản trong một dải giá; rút xong NFT có thể vẫn còn nhưng chuyển trạng thái không hoạt động.
* V3 không hỗ trợ hợp đồng phức tạp như chia thưởng LP, chia thưởng người giữ; chỉ hỗ trợ token chuẩn. Token có cơ chế phải thêm V2.
* Giá ra khỏi dải thì vị thế ngừng kiếm phí, có thể chỉ còn một bên tài sản; cần chủ động chỉnh dải.
* Pool V3 khó khóa trên nền tảng khóa bên thứ ba như V2; xác nhận trước khi cam kết thanh khoản dài hạn.
* Trên Arbitrum, Uniswap chỉ có V3; cần cơ chế V2 thì dùng SushiSwap V2.

## Câu hỏi thường gặp

### Q: Chọn V3 hay V2?

**A:** Token chuẩn, muốn tăng hiệu quả vốn thì dùng V3; token có chia thưởng, thuế chuyển khoản hoặc cơ chế khác thì dùng V2.

### Q: Dải giá hẹp có tốt hơn không?

**A:** Dải càng hẹp hiệu quả vốn càng cao, nhưng giá càng dễ ra khỏi dải và ngừng kiếm phí. Đặt theo nhận định giá, đừng chỉ nhìn lợi nhuận tối đa.

### Q: Rút xong sao vẫn thấy NFT vị thế?

**A:** Vị thế V3 là NFT. Rút thanh khoản xong NFT có thể vẫn còn nhưng bị đánh dấu không hoạt động, không sinh phí nữa.

### Q: Pool V3 khóa được không?

**A:** Nền tảng khóa bên thứ ba hỗ trợ V3 hạn chế. Cần cam kết khóa dài hạn thì tạo pool V2 trước rồi dùng công cụ khóa.

### Q: Vì sao token chia thưởng không thêm được V3?

**A:** V3 chỉ hỗ trợ ERC-20 chuẩn; cơ chế chia thưởng, thuế chuyển khoản trong pool V3 có thể không hoạt động đúng, thậm chí làm giao dịch thất bại.
