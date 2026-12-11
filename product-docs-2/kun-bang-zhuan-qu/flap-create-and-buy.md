---
description: "Tạo token trên Flap và cho nhiều ví mua đầu cùng khối; hỗ trợ chỉ bundle sàn nội bộ hoặc phát hành thẳng ra sàn ngoài, token chuẩn/có thuế, vault và địa chỉ vanity."
---

# Hướng dẫn tạo token Flap và mua theo bó

**Sàn nội bộ Flap của GTokenTool** đóng gói 「tạo token Flap」và 「mua đầu bằng nhiều ví」thành một bó, cố gắng cho tạo và mua rơi vào cùng khối. Trang có hai cách phát hành:

* **Chỉ bundle sàn nội bộ**: tạo và mua nội bộ cùng khối, không chuyển ra sàn ngoài;
* **Tạo và phát hành thẳng ra sàn ngoài**: mua đầy sàn nội bộ rồi tiếp tục mua đầu trên PancakeSwap (cần ít nhất 3 ví).

Toàn bộ quy trình **không cần kết nối ví trình duyệt**; thanh toán và tạo do ví nhập hoặc tạo trong trang thực hiện, khóa riêng chỉ ký cục bộ.

## Video hướng dẫn

{% embed url="https://youtu.be/_ojrVjQIZ9g" %}

## Chuẩn bị

1. Một máy tính hoặc điện thoại.
2. Ví BSC ([Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Nhiều địa chỉ ví **hoàn toàn mới**: ví 1 tạo và thanh toán; chỉ bundle nội bộ cần ít nhất 1 ví, tạo và phát hành thẳng sàn ngoài cần ít nhất 3 ví (1 tạo, 1 nội bộ, 1 ngoài).
4. Ví 1 chuẩn bị đủ BNB: phí dịch vụ + phí tạo + Gas; các ví khác để dư khoảng 0.001 BNB Gas.
5. Số tiền mua từng ví.

{% hint style="info" %}
Tên token, địa chỉ và số dư trong ảnh chỉ để minh họa; khi thao tác hãy thay bằng token và ví của bạn.
{% endhint %}

## Các bước thao tác

### 1. Mở sàn nội bộ Flap và chọn cách phát hành

Vào `https://www.gtokentool.com/flap`, xác nhận mạng ở góc phải trên là **BNB Chain**.

Trong 「Cách phát hành」chọn:

* **Chỉ bundle sàn nội bộ**: chỉ tạo + mua nội bộ, không chuyển sàn ngoài;
* **Tạo và phát hành thẳng sàn ngoài**: mua đầy nội bộ rồi mua đầu trên PancakeSwap, cần ít nhất 3 ví (1 tạo, 1 nội bộ, 1 ngoài).

<figure><img src="../.gitbook/assets/en-bz-flap-page-top.png" alt=""><figcaption><p>Sàn nội bộ Flap: xác nhận mạng rồi chọn cách phát hành</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-launch-mode.png" alt=""><figcaption><p>Cách phát hành: chỉ bundle nội bộ / tạo và phát hành thẳng sàn ngoài</p></figcaption></figure>

### 2. Chuẩn bị ví

Trong 「Ví hàng loạt」nhấp 「Tạo ví」hoặc 「Nhập ví」:

* **Tạo ví**: điền số lượng rồi nhấp 「Tạo」, ví mã hóa lưu trong trình duyệt máy; tạo xong xuất khóa riêng sao lưu ngay.
* **Nhập ví**: mỗi dòng một khóa riêng.

Ví 1 chịu tạo và trả toàn bộ phí dịch vụ; mỗi ví để dư khoảng 0.001 BNB Gas. Xong nhấp 「Tiếp theo」.

<figure><img src="../.gitbook/assets/en-bz-flap-wallets-step.png" alt=""><figcaption><p>01 Chuẩn bị ví: tạo hoặc nhập, ví đầu chịu tạo và thanh toán</p></figcaption></figure>

### 3. Điền thông tin token

Trong 「Thông tin token」điền:

* **Logo / URL media**: upload ảnh hoặc dán liên kết, hỗ trợ JPG / PNG / GIF / SVG, khuyến nghị không quá 1M.
* **Tên token / ký hiệu / mô tả**.
* **Coin bể gốc**: mặc định BNB (coin gốc); cũng có thể chọn coin/token cổ phiếu thường dùng trên trang hoặc dán địa chỉ hợp đồng.
* **Website / X / Telegram**: không bắt buộc.

Điền xong 「Tiếp theo」mới bấm được; thiếu ảnh hoặc tên thì đầu wizard nhắc thiếu gì.

<figure><img src="../.gitbook/assets/en-bz-flap-token-details.png" alt=""><figcaption><p>02 Điền token: logo, tên, ký hiệu, mô tả, coin bể gốc và liên kết xã hội</p></figcaption></figure>

### 4. Đặt thuế (tùy chọn)

Không cần thuế giao dịch thì bỏ qua. Cần token có thuế thì chọn 「Bật thuế」và điền:

* **Thuế mua / bán**: 1%–10%;
* **Thời gian bảo vệ chống 「đào, rút, bán」**: 0–365 ngày, 0 là không bật;
* **Phân bổ thuế**: phần ví, đốt, chia thưởng, thanh khoản — **tổng phải bằng 100%**;
* **Ví nhận**: bắt buộc khi phần ví khác 0;
* **Số nắm tối thiểu để nhận chia thưởng**: mặc định 10,000 token;
* **Coin chia thưởng**: theo coin quyên góp, token này hoặc token tùy chỉnh.

Trang hiển thị thời gian thực 「Tổng hiện tại x%」, chỉ 100% mới đi tiếp được.

<figure><img src="../.gitbook/assets/en-bz-flap-tax-allocation.png" alt=""><figcaption><p>Tổng bốn phần phân bổ thuế phải bằng 100%</p></figcaption></figure>

### 5. Bật vault (tùy chọn)

Cần cấu hình thuế theo quy tắc vault thì chọn 「Bật vault」trong 「Hiện thêm cài đặt」. Vault yêu cầu bật thuế trước và dùng coin bể gốc BNB.

Thứ tự: chọn vault factory (hoặc dán địa chỉ) → nhấp 「Đọc tham số vault」→ điền các trường vault yêu cầu → tiếp tục. Không cần vault thì để trống.

<figure><img src="../.gitbook/assets/en-bz-flap-vault.png" alt=""><figcaption><p>Vault (Vault) là tính năng tùy chọn, cần bật thuế và dùng coin bể gốc BNB</p></figcaption></figure>

### 6. Cài đặt mua

Vào 「Cài đặt mua」, trang chia ví thành hai nhóm nội bộ và ngoài (chọn 「Chỉ bundle nội bộ」thì chỉ có nội bộ):

* Mỗi ví tham gia phải điền **số tiền mua lớn hơn 0**;
* Số lượng giống nhau dùng 「Số tiền mua đồng nhất」+「Áp dụng cho tất cả」;
* Muốn mua hết theo số dư nhấp 「Tất cả theo số dư tối đa」;
* Token chuẩn có **giới hạn nắm mỗi ví (khoảng 2% tổng cung)**; muốn mua đầy nội bộ một lần, trang sẽ nhắc còn thiếu mấy ví và có thể tự tạo bổ sung;
* Token có thuế không có giới hạn này, lệnh cuối mua đầy nội bộ.

Ví 1 chịu tạo và trả toàn bộ phí dịch vụ, cũng có thể tham gia mua; các ví còn lại chia nhau mua nội bộ và ngoài.

<figure><img src="../.gitbook/assets/en-bz-flap-buy-settings.png" alt=""><figcaption><p>03 Cài đặt mua: điền số tiền từng dòng, trang tổng hợp phí</p></figcaption></figure>

### 7. Kiểm tra và tạo

Vào 「Kiểm tra và tạo」, trước hết nhấp **Kiểm tra cấu hình**:

* Kiểm tra sẽ sinh địa chỉ vanity dùng cho lần tạo này (hậu tố có thuế 7777, chuẩn 8888, công cụ tự đào);
* Mô phỏng toàn bó từng lệnh, **kiểm tra qua không gửi giao dịch, không trừ phí**;
* Kiểm tra qua thì 「Xác nhận tạo」mới bấm được.

Nhấp **Xác nhận tạo**, trang ký cục bộ và gửi: phí dịch vụ nền tảng, tạo token, mua từng ví vào cùng bundle. Thành công hiển thị 「Đã gửi x lệnh」và địa chỉ hợp đồng token lần này.

<figure><img src="../.gitbook/assets/en-bz-flap-review-create.png" alt=""><figcaption><p>04 Kiểm tra và tạo: kiểm tra cấu hình trước, rồi xác nhận tạo</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-check-passed.png" alt=""><figcaption><p>Kiểm tra qua: không gửi giao dịch, không trừ phí</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-created.png" alt=""><figcaption><p>Tạo thành công: hiển thị địa chỉ token và các bước đã xong</p></figcaption></figure>

## Kết quả và lưu ý

* 「Chỉ bundle nội bộ」chỉ tạo + mua nội bộ; 「Tạo và phát hành thẳng sàn ngoài」tiếp tục mua đầu trên PancakeSwap, cần ít nhất 3 ví.
* Token chuẩn giới hạn khoảng 2% tổng cung mỗi ví, muốn mua đầy nội bộ cần nhiều ví chia nhau; token có thuế không có giới hạn này.
* Hậu tố vanity do công cụ tự sinh: có thuế 7777, chuẩn 8888; kiểm tra cấu hình chỉ tính toán và mô phỏng, không gửi giao dịch, không trừ phí.
* Phí dịch vụ ≤10 địa chỉ 0.03 BNB/địa chỉ, >10 0.005 BNB/địa chỉ, ví 1 trả; Gas và tiền mua từng ví tính riêng.
* Khóa riêng chỉ ký cục bộ; dùng ví mới hoàn toàn, thay ngay sau khi tạo xong.

## Câu hỏi thường gặp

### Q: Chọn cách phát hành nào?

**A:** Chỉ muốn tạo và mua đầu trong sàn nội bộ thì chọn 「Chỉ bundle nội bộ」; muốn mua đầy nội bộ rồi mua đầu ngay trên PancakeSwap thì chọn 「Tạo và phát hành thẳng sàn ngoài」và chuẩn bị ít nhất 3 ví.

### Q: Vì sao token chuẩn báo 「còn thiếu mấy ví」?

**A:** Token chuẩn mỗi ví tối đa khoảng 2% tổng cung. Muốn mua đầy nội bộ một lần cần đủ ví chia nhau; trang nhắc còn thiếu bao nhiêu và có thể tự tạo bổ sung. Token có thuế không bị giới hạn này.

### Q: Tính năng này thu phí thế nào?

**A:** Thu theo bậc: từ 10 địa chỉ trở xuống **0.03 BNB/địa chỉ**, trên 10 địa chỉ tính **0.005 BNB/địa chỉ**, ví 1 trả chung. Phí tạo, tiền mua và Gas từng ví tính riêng.

### Q: 「Kiểm tra cấu hình」có tốn tiền không?

**A:** Không. Kiểm tra chỉ tính địa chỉ vanity và mô phỏng cả bó, không gửi giao dịch, không trừ phí; kiểm tra qua rồi nhấp 「Xác nhận tạo」mới thực sự gửi.

### Q: Địa chỉ vanity là gì?

**A:** Flap yêu cầu địa chỉ token sinh ra có hậu tố cố định: token có thuế 7777, token chuẩn 8888. Công cụ tự đào salt trong 「Kiểm tra cấu hình」, bạn không cần làm tay.

### Q: Có nhất thiết bật vault không?

**A:** Không. Vault là tính năng nâng cao cấu hình thuế theo quy tắc vault, yêu cầu bật thuế và dùng coin bể gốc BNB; phát hành thông thường để trống.

### Q: Khóa riêng có an toàn không?

**A:** Khóa riêng chỉ ký cục bộ trong trình duyệt, không tải lên máy chủ. Dùng ví mới chuyên dụng, thay ngay sau khi tạo xong.
