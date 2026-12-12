---
description: "Gom BNB hoặc token BEP20 từ nhiều ví về một địa chỉ chính, quản lý tài sản thống nhất."
---

# Thu gom hàng loạt

**Công cụ thu gom hàng loạt của GTokenTool** là giải pháp hợp nhất vốn mạnh mẽ, tổng hợp tài sản nhiều ví một lần. Công cụ hỗ trợ **thu gom theo loại tài sản, nhập khóa riêng nhiều địa chỉ, thực thi hoàn toàn tự động**, gom tài sản phân tán về một nơi. Ưu điểm là đơn giản hóa quản lý vốn, nâng cao hiệu quả hợp nhất và ngưỡng thao tác rất thấp. Đặc biệt phù hợp **nhà đầu tư Web3, người chuyên airdrop và đội quản lý tài sản** có nhiều ví phụ.

## Video hướng dẫn

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## Chuẩn bị

* Khóa riêng các ví nguồn cần thu gom, mỗi dòng một khóa.
* Địa chỉ nhận và tài sản cần thu gom.
* Mỗi ví nguồn để một ít coin gốc trả Gas.

## Các bước thao tác

### 1. Điền cài đặt thu gom

Mở [Thu gom hàng loạt](https://gtokentool.com/collection?chainId=56), để trống địa chỉ token là thu gom coin gốc; điền địa chỉ đích “Thu gom về”, “Mỗi ví chuyển bao nhiêu”để trống nghĩa là giữ đủ Gas rồi chuyển hết phần còn lại.

<figure><img src="../.gitbook/assets/en-ft-sweep-settings.png" alt=""><figcaption><p>Địa chỉ token, đích thu gom và số lượng mỗi ví</p></figcaption></figure>

### 2. Nhập ví nguồn

Mỗi ví một dòng khóa riêng, hoặc cách nhau bằng dấu phẩy/khoảng trắng. Khóa riêng chỉ nằm trong bộ nhớ trang để ký cục bộ, không tải lên, không ghi ra đĩa; nhập xong sẽ liệt kê ví và số dư nhận diện được.

<figure><img src="../.gitbook/assets/en-ft-sweep-wallets.png" alt=""><figcaption><p>Nhập xong hiển thị ví và số dư nhận diện được</p></figcaption></figure>

### 3. Bắt đầu thu gom và xác nhận trong ví

Kiểm tra địa chỉ đích và số ví, nhấp “Bắt đầu thu gom”; mỗi ví tự trả Gas, ví không đủ số dư sẽ bị bỏ qua kèm lý do.

<figure><img src="../.gitbook/assets/en-ft-sweep-submit.png" alt=""><figcaption><p>Kiểm tra rồi bắt đầu thu gom</p></figcaption></figure>

## Kết quả và lưu ý

* Công cụ gom tài sản nhiều ví nguồn về một địa chỉ nhận.
* Khóa riêng chỉ ký cục bộ; dùng ví phụ chuyên thu gom, không dùng ví giữ tài sản lâu dài.
* Trước khi thu gom nên chạy thử lượng nhỏ, xác nhận tài sản và địa chỉ đúng.

## Câu hỏi thường gặp

### Q: Thu gom hàng loạt hỗ trợ tài sản nào?

**A:** Hỗ trợ thu gom BNB trên BSC và mọi token chuẩn BEP20; mỗi lần chỉ chọn một loại tài sản.

### Q: Điền sai địa chỉ có lấy lại được không?

**A:** Giao dịch on-chain không thể đảo ngược; địa chỉ đã gửi lên chuỗi không thu hồi hay sửa được, nhất định kiểm tra kỹ địa chỉ nhận.

### Q: Phí bao nhiêu?

**A:** Trang EVM (BNB Chain, Ethereum, Base…) hiện không thu phí dịch vụ nền tảng cho thu gom hàng loạt, chỉ trả Gas on-chain từng ví, nên mỗi ví cần để một ít coin gốc, nếu không giao dịch thất bại. Trang Solana, TON, Sui, Tron thu theo tiêu chuẩn riêng, xem [Phí dịch vụ](../fu-wu-fei-yong.md).

