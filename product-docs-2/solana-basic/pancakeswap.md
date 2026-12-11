---
description: "Thêm hoặc rút thanh khoản V2 trên PancakeSwap, gồm kết nối ví, chọn cặp, approve và rút pool."
---

# Hướng dẫn thêm / rút thanh khoản PancakeSwap

PancakeSwap là DEX phổ biến nhất trên BSC. Bài này theo quy trình chuẩn V2: ghép token với coin bể gốc như BNB, USDT và thêm thanh khoản; việc rút pool cũng làm trên cùng trang thanh khoản.

## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), đã chuyển sang BSC.
2. Trong ví có một ít BNB trả Gas và hai loại token muốn thêm pool.
3. Địa chỉ hợp đồng token. Tránh chọn nhầm coin giả trùng tên.
4. Xác định giá khởi điểm: pool V2 định giá theo tỷ lệ số lượng nạp hai bên.
5. Token có thuế chuyển khoản, chia thưởng hoặc giới hạn mỗi địa chỉ chỉ thêm được V2, không thêm V3.

## Các bước thao tác

### 1. Kết nối ví

Truy cập PancakeSwap: [https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc), nhấp góc phải trên để kết nối ví.

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>Mở PancakeSwap</p></figcaption></figure>

Chọn MetaMask và xác nhận trong ví.

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>Chọn ví</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>Kết nối thành công</p></figcaption></figure>

### 2. Mở trang thanh khoản và chọn V2

Trong menu tìm 「Earn」→「Farm / Liquidity」, hoặc mở thẳng [trang vị thế thanh khoản](https://pancakeswap.finance/liquidity/positions).

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>Vào thanh khoản</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>Trang vị thế thanh khoản</p></figcaption></figure>

Nhấp 「Thêm thanh khoản」.

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>Thêm thanh khoản</p></figcaption></figure>

### 3. Chọn cặp giao dịch

Chọn hai token: thường bên trái chọn BNB hoặc USDT, bên phải chọn token của bạn.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>Chọn cặp giao dịch</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>Tìm token của bạn</p></figcaption></figure>

Chọn xong cặp, nhớ chọn 「Thêm thanh khoản V2」. V3 chỉ phù hợp token chuẩn; token có cơ chế phải thêm V2.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>Chọn V2</p></figcaption></figure>

### 4. Nhập số lượng, approve và thêm

Điền số lượng hai bên theo kế hoạch. Tỷ lệ hai số lượng chính là giá khởi điểm: ví dụ 1000 USDT + 1000 token nghĩa là giá lên sàn 1U.

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>Nhập số lượng hai bên</p></figcaption></figure>

Lần lượt approve USDT và token của bạn.

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>Approve token</p></figcaption></figure>

Approve thành công thì nhấp 「Thêm」và xác nhận trong ví. Xong quay lại trang thanh khoản là thấy thông tin pool.

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>Thêm hoàn tất</p></figcaption></figure>

### 5. Rút thanh khoản (rút pool)

Tìm vị thế của bạn trên trang thanh khoản, nhấp 「Quản lý cặp này」.

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>Quản lý vị thế</p></figcaption></figure>

Nhấp 「Rút」.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>Rút thanh khoản</p></figcaption></figure>

Chọn tỷ lệ rút: 50% rút một nửa, `Tối đa` rút 100%.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>Chọn tỷ lệ rút</p></figcaption></figure>

Nhấp approve và phê duyệt trong ví.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>Approve</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>Xác nhận trong ví</p></figcaption></figure>

Nhấp 「Rút」, xác nhận từng bước để rút thanh khoản. Về trang thanh khoản, vị thế sẽ biến mất.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>Xác nhận rút</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>Chờ lên chuỗi</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>Hoàn tất</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>Xác nhận trong ví</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>Vị thế đã rút</p></figcaption></figure>

## Kết quả và lưu ý

* Thêm pool thành công, bạn nhận token LP và kiếm phí cặp giao dịch theo phần.
* Chỉ rút được phần của mình; không rút được thanh khoản người khác thêm vào.
* Không chuyển token trực tiếp đến địa chỉ pool; muốn thêm pool chỉ dùng 「Thêm thanh khoản」.
* Pool càng lớn giao dịch càng mượt. PancakeSwap một lệnh thường không vượt 25% dự trữ pool; pool quá nhỏ dễ báo 「thiếu thanh khoản」.
* Token có thuế chuyển khoản, chia thưởng hoặc callback chỉ thêm V2; thêm V3 có thể không hoạt động đúng.

## Câu hỏi thường gặp

### Q: Lần đầu thêm pool cần bao nhiêu token?

**A:** Không có yêu cầu cứng, tùy tokenomics và kế hoạch giá. Thường khuyến nghị pool không dưới 300U hoặc 1 BNB để giao dịch mượt hơn.

### Q: Báo thiếu thanh khoản nghĩa là gì?

**A:** Pool quá nhỏ, lượng giao dịch một lệnh vượt tỷ lệ pool chịu được. Giảm số tiền hoặc thêm pool cho lớn hơn.

### Q: Rút pool có rút luôn thanh khoản người khác không?

**A:** Không. Chỉ rút được phần LP bạn nắm; phần của người khác trong pool không bị ảnh hưởng.

### Q: Chuyển coin trực tiếp vào địa chỉ pool được không?

**A:** Không. Chuyển trực tiếp sẽ bị bot arbitrage lợi dụng; cách đúng là 「Thêm thanh khoản」trong PancakeSwap.

### Q: Chọn V2 hay V3?

**A:** Token có thuế chuyển khoản, chia thưởng hoặc cơ chế khác chỉ thêm được V2; V3 hiện chỉ phù hợp token chuẩn.
