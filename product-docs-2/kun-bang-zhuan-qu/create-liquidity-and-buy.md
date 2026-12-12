---
description: "Vừa tạo pool thanh khoản PancakeSwap V2 vừa mua lần đầu bằng nhiều ví: tạo pool và mua được đóng gói trong cùng khối."
---

# Tạo pool và mua tranh cùng lúc (chỉ BNB)

Token mới phát hành không có giá vì chưa có cặp giao dịch — giá chỉ tồn tại trong bể thanh khoản. **Tạo pool và mua tranh cùng lúc** đóng gói “tạo pool V2”và “mua lần đầu bằng nhiều ví”thành một bó giao dịch, sao cho lệnh tạo pool và các lệnh mua rơi vào cùng khối, giảm khoảng thời gian để bot chen ngang.

Toàn bộ quy trình **không cần kết nối ví trình duyệt**: tạo pool và phí nền tảng do ví tạo (nhập khóa riêng) khởi tạo, ví mua thêm bằng cách nhập khóa riêng hoặc tạo mới; khóa riêng chỉ ký cục bộ.

## Chuẩn bị

1. Một máy tính hoặc điện thoại.
2. Ví BSC ([Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Khóa riêng ví tạo: chịu trách nhiệm tạo pool, trả phí nền tảng và Gas.
4. Địa chỉ TokenA (coin định giá) và TokenB (token dự án) cùng số lượng thêm pool.
5. Khóa riêng các ví tham gia mua lần đầu và số tiền mua của từng ví.
6. Phí dịch vụ nền tảng 0.005 BNB/địa chỉ, ví tạo trả chung; mỗi ví mua để dư khoảng 0.001 BNB Gas.

## Các bước thao tác

### 1. Mở trang và xác nhận mạng

Vào [https://www.gtokentool.com/createLiquidityAndBuy?chainId=56](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56), xác nhận mạng ở góc phải trên là **BNB Chain**.

Trang không cần kết nối ví; ví tạo pool nhập khóa riêng ở bước 2.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-page.png" alt=""><figcaption><p>Tạo pool và mua tranh: tạo pool cùng nhiều ví mua trong cùng khối</p></figcaption></figure>

### 2. Nhập khóa riêng ví tạo

Điền khóa riêng vào “Khóa riêng ví tạo thanh khoản” (64 ký tự hex, có thể kèm 0x).

Bên dưới hiển thị **địa chỉ ví** và **số dư BNB**. Tạo pool, phí nền tảng và Gas cho lệnh mua của ví tạo đều trừ từ đây; số dư phải đủ.

{% hint style="danger" %}
Hãy dùng ví tạo pool hoàn toàn mới, không dùng ví giữ tài sản lâu dài; khóa riêng chỉ ký cục bộ, không tải lên, không ghi ra đĩa.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-liqbuy-creator-key.png" alt=""><figcaption><p>Nhập khóa riêng ví tạo, trang hiển thị địa chỉ và số dư BNB</p></figcaption></figure>

### 3. Điền tham số thanh khoản

* **TokenA**: coin định giá, mặc định WBNB, chọn coin thường dùng trong danh sách hoặc dán địa chỉ hợp đồng ERC-20.
* **Số lượng TokenA**: lượng coin định giá đưa vào pool.
* **Địa chỉ TokenB**: địa chỉ hợp đồng token bạn phát hành.
* **Số lượng TokenB**: lượng token dự án đưa vào pool.

Hai số lượng quyết định giá mở bán: `Số lượng TokenA ÷ Số lượng TokenB` là giá khởi điểm. Điền xong, trang hiển thị ký hiệu, độ chính xác và số dư ví.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-liquidity-params.png" alt=""><figcaption><p>Điền địa chỉ và số lượng TokenA / TokenB</p></figcaption></figure>

### 4. Đặt công tắc giao dịch (tùy chọn)

Nếu hợp đồng TokenB có phương thức không tham số kiểu “mở giao dịch” (ví dụ `openTrading`), có thể chọn “Công tắc giao dịch”và điền tên phương thức. Sau khi tạo pool sẽ gọi phương thức này, tránh phải mở giao dịch thủ công.

Không chắc TokenB có phương thức này thì để trống.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-trading-switch.png" alt=""><figcaption><p>Công tắc giao dịch: sau tạo pool gọi phương thức không tham số của TokenB để mở hoán đổi</p></figcaption></figure>

### 5. Nhập hoặc tạo ví mua

Trong “Cài đặt tham số mua · Hộp công cụ”nhấp “Tạo ví”hoặc “Nhập ví”:

* Số tiền mua của từng ví điền trực tiếp ở cột “Số tiền mua”, mỗi dòng đều phải điền;
* Số lượng giống nhau dùng “Số tiền mua đồng nhất”+“Áp dụng cho tất cả”;
* Mỗi ví để dư khoảng 0.001 BNB làm Gas;
* Phí dịch vụ nền tảng và phí tạo pool do ví tạo phía trên trả chung; ví trong bảng chỉ chịu lệnh mua và Gas của mình.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-buy-wallets.png" alt=""><figcaption><p>Tạo 3 ví mua, điền số tiền mua từng dòng</p></figcaption></figure>

### 6. Nhấp “Xác nhận”

Xác nhận “Tổng phí dịch vụ” (0.005 BNB/địa chỉ) và tổng mua rồi nhấp “Xác nhận”.

Trang sẽ mô phỏng toàn bó trước; lệnh nào không qua là dừng, không mất tiền. Mô phỏng qua mới ký cục bộ và gửi:

1. Phí dịch vụ nền tảng;
2. Approve TokenB (nếu cần);
3. Tạo pool thanh khoản V2;
4. Mua lần đầu từng ví.

Thành công thì “Trạng thái”hiển thị **Đã lên chuỗi**, bên dưới liệt kê từng giao dịch trong bó (ví dụ 3 ví thì tổng 6 lệnh), mã có thể nhấp “Trình duyệt khối”để xem.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-on-chain.png" alt=""><figcaption><p>Tạo pool và mua thành công: phí nền tảng, tạo pool và các lệnh mua cùng khối</p></figcaption></figure>

## Kết quả và lưu ý

* Tạo pool và lệnh mua lần đầu các ví cố gắng rơi vào cùng khối để có vị thế mua sớm; đây là giảm khoảng thời gian, không bảo đảm mua được giá thấp nhất.
* Phí dịch vụ nền tảng 0.005 BNB/địa chỉ, ví tạo trả chung; mỗi ví mua để thêm Gas.
* Trước khi tạo pool sẽ mô phỏng cả bó; lệnh nào không qua là dừng, không mất tiền; mô phỏng qua mới gửi.
* Khóa riêng chỉ ký cục bộ, không tải lên máy chủ. Nên dùng ví mới hoàn toàn và thay sau khi xong.
* Trang hỗ trợ mạng chính và testnet BNB Chain, nhưng testnet không có dịch vụ đóng gói cùng khối thật; phát hành chính thức lấy mạng chính làm chuẩn.

## Câu hỏi thường gặp

### Q: Vì sao tạo pool và mua tranh thất bại?

**A:** Thường do BNB của ví tạo không đủ phí nền tảng, tạo pool và Gas, hoặc một ví mua thiếu BNB. Trang sẽ chỉ rõ lệnh thứ mấy không qua; giai đoạn mô phỏng không mất tiền.

### Q: Phí dịch vụ tính thế nào?

**A:** Phí nền tảng 0.005 BNB/địa chỉ, ví tạo trả chung; Gas tạo pool và Gas từng ví mua tính riêng. Tối đa 46 ví.

### Q: Số lượng thêm pool có yêu cầu tỷ lệ không?

**A:** Không bắt buộc. Số lượng TokenA ÷ TokenB là giá khởi điểm, đặt theo mô hình kinh tế và giá mở bán dự kiến.

### Q: Công tắc giao dịch có nhất thiết phải điền?

**A:** Chỉ cần khi hợp đồng TokenB có phương thức không tham số kiểu “mở giao dịch”; không có thì để trống, không ảnh hưởng tạo pool và mua.

### Q: Trang này hỗ trợ testnet không?

**A:** Trang hỗ trợ mạng chính và testnet BNB Chain, nhưng phát hành chính thức lấy mạng chính làm chuẩn; testnet không có dịch vụ đóng gói cùng khối thật, hành vi có thể khác.

### Q: Khóa riêng có an toàn không?

**A:** Khóa riêng chỉ ký cục bộ, không tải lên máy chủ. Hãy dùng ví mới chuyên dụng và thay ngay sau khi tạo pool xong.
