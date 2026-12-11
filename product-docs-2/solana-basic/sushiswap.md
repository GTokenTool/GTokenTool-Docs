---
description: "Thêm hoặc rút thanh khoản trên SushiSwap: chọn cặp, mức phí, approve và rút pool."
---

# Hướng dẫn thêm / rút thanh khoản SushiSwap

SushiSwap là sàn phi tập trung dùng mô hình AMM; trang gom thêm và rút thanh khoản vào cùng một lối vào pool. Bài này đi toàn bộ quy trình theo kiểu vị thế V2.

## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)).
2. Trong ví có coin gốc trả Gas và hai token muốn thêm pool.
3. Xác định mạng và cặp giao dịch. SushiSwap có trên nhiều chuỗi; chọn nhầm mạng sẽ không thấy pool.
4. Địa chỉ hợp đồng token và coin bể gốc, tránh chọn nhầm coin giả trùng tên.

## Các bước thao tác

### 1. Mở pool và kết nối ví

Truy cập [https://www.sushi.com/pools](https://www.sushi.com/pools), nhấp `Create Position` và kết nối ví.

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>Mở pool SushiSwap</p></figcaption></figure>

### 2. Chọn mạng và cặp giao dịch

Xác nhận mạng ở góc phải trên đúng, rồi chọn hai token muốn thêm thanh khoản.

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>Chọn mạng và cặp giao dịch</p></figcaption></figure>

### 3. Chọn phí và dải giá

Chọn mức phí theo loại tài sản và đặt dải giá.

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>Chọn phí và dải giá</p></figcaption></figure>

### 4. Nhập số lượng thanh khoản và approve

Điền số lượng hai bên, làm theo hướng dẫn trên trang để approve.

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>Nhập số lượng và approve</p></figcaption></figure>

### 5. Xem trước và xác nhận

Nhấp `Preview` để xem chi tiết.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>Xem trước</p></figcaption></figure>

Xác nhận rồi nhấp `Add Liquidity`, xác nhận giao dịch trong ví. Xong, token LP vào ví bạn.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>Thêm thanh khoản</p></figcaption></figure>

### 6. Rút thanh khoản

Nhấp `Pools` → `My Positions`, tìm vị thế và mở ra.

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>Vị thế của tôi</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>Chi tiết vị thế</p></figcaption></figure>

Nhấp `Decrease Liquidity`.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>Giảm thanh khoản</p></figcaption></figure>

Điền số lượng rút, nhấp `Remove`, xác nhận trong ví.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>Xác nhận rút</p></figcaption></figure>

## Kết quả và lưu ý

* Thêm pool thành công, bạn nhận token LP và kiếm phí cặp giao dịch theo phần.
* Chỉ rút được phần của mình, không rút thanh khoản người khác.
* Lần đầu thêm hoặc rút pool thường cần approve; lần sau thường không phải lặp lại.
* Token có thuế chuyển khoản, chia thưởng hoặc callback thì thêm pool theo kiểu V2, không chọn vị thế dải giá V3.
* Mỗi bước đều mất Gas; kiểm tra mạng và địa chỉ hợp đồng trước khi gửi.

## Câu hỏi thường gặp

### Q: SushiSwap hỗ trợ những chuỗi nào?

**A:** SushiSwap có trên nhiều chuỗi EVM. Trước khi thêm thanh khoản, xác nhận mạng ở góc phải trên trùng với chuỗi của token.

### Q: Rút pool nhận lại lượng bằng lúc nạp không?

**A:** Không. Lấy lại hai token theo tỷ lệ hiện tại; số lượng thay đổi theo giá và phí kiếm được, có thể có tổn thất tạm thời.

### Q: Thêm pool xong có rút bất cứ lúc nào không?

**A:** Được; rút pool không mất phí nền tảng, chỉ trả Gas.

### Q: Vì sao không thấy vị thế của mình?

**A:** Trước hết xác nhận địa chỉ ví, mạng và trang pool đúng; chọn nhầm mạng hoặc nhầm ví đều không thấy vị thế.
