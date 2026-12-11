---
description: "Tổng quan bán một cú nhấp: chọn FOUR.MEME, PancakeSwap V2 hay V3, phí và an toàn khóa riêng."
---

# Bán một cú nhấp (FOUR / V2 / V3)

Bán một cú nhấp là cùng một lối vào, DEX chọn được **sàn nội bộ FOUR.MEME**, **SWAP(V2)** và **SWAP(V3)**: nhập nhiều ví, mỗi ví điền số lượng bán riêng, approve, bán và phí dịch vụ gửi cùng nhau, cố gắng rơi vào cùng khối để tránh một lệnh lớn đè giá.

Chọn mức nào tùy thanh khoản token hiện nằm ở đâu. Các bước chi tiết chia theo DEX trong ba bài dưới:

* [Hướng dẫn bán FOUR một cú nhấp](../kun-bang-zhuan-qu/four-sell.md): token còn trên sàn nội bộ FOUR.MEME.
* [Hướng dẫn bán PancakeSwap V2 một cú nhấp](../kun-bang-zhuan-qu/pancakeswap-v2-sell.md): token ở pool V2 chuẩn.
* [Hướng dẫn bán PancakeSwap V3 một cú nhấp](../kun-bang-zhuan-qu/pancakeswap-v3-sell.md): token ở pool thanh khoản tập trung V3, cần chọn Fee Tier.

## Chuẩn bị

1. Một máy tính hoặc điện thoại.
2. Ví BSC ([Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Địa chỉ token muốn bán và DEX chứa nó: FOUR, V2 hoặc V3.
4. V2/V3 cần xác nhận coin bể gốc; V3 còn phải xác nhận mức phí (0.01% / 0.05% / 0.25% / 1%).
5. Khóa riêng các ví giữ token cần bán, mỗi ví để dư khoảng 0.001 BNB Gas.
6. Phí dịch vụ: từ 10 địa chỉ trở xuống 0.008 BNB/địa chỉ, trên 10 địa chỉ tính 0.005 BNB/địa chỉ, ví thứ 1 trả chung.

## Các bước thao tác

### 1. Trước hết xác nhận token ở pool nào

* Còn trên sàn nội bộ FOUR.MEME: dùng bán FOUR.
* Đã tốt nghiệp sang PancakeSwap V2: dùng SWAP(V2).
* Ở pool thanh khoản tập trung V3: dùng SWAP(V3), xác nhận Fee Tier.

Chọn nhầm DEX sẽ không đọc được báo giá.

### 2. Mở trang bán một cú nhấp, chọn DEX

Mở [https://www.gtokentool.com/FourSell?chainId=56](https://www.gtokentool.com/FourSell?chainId=56), xác nhận mạng ở góc phải trên là **BNB Chain**. Trang không cần kết nối ví.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Trang bán một cú nhấp: góc phải trên xác nhận BNB Chain</p></figcaption></figure>

Trong 「Chọn DEX」nhấp mức tương ứng: FOUR.MEME, SWAP(V2) hoặc SWAP(V3).

### 3. Điền token, coin bể gốc và trượt giá

* Điền địa chỉ hợp đồng token, xác nhận tên, ký hiệu và độ chính xác.
* V2/V3 chọn coin bể gốc; V3 chọn thêm Fee Tier.
* Đặt trượt giá: báo giá từng ví giảm theo tỷ lệ này làm mức khớp tối thiểu. Trượt giá quá nhỏ dễ thất bại, quá lớn có thể nhận giá kém.

### 4. Nhập hoặc tạo ví

Nhấp 「Tạo ví」hoặc 「Nhập ví」:

* **Tạo ví**: điền số lượng rồi tạo, ví được mã hóa lưu trong trình duyệt máy; tạo xong xuất khóa riêng sao lưu ngay.
* **Nhập ví**: mỗi dòng một khóa riêng.

Mỗi ví giữ ít nhất 0.001 BNB làm Gas.

### 5. Điền số lượng bán từng dòng

Ở cột 「Số lượng bán」điền cho từng ví:

* Số lượng giống nhau: điền một số vào 「Số lượng bán đồng nhất」và nhấp 「Áp dụng cho tất cả」.
* Bán hết: nhấp 「Tối đa」ở dòng đó.
* Mỗi dòng đều phải điền; để trống sẽ được nhắc đích danh.

### 6. Nhấp 「Bán một cú nhấp」

Trang lần lượt lấy báo giá → lấy nonce → mô phỏng cả bó → ký cục bộ → gửi bundle → chờ đóng gói. Lệnh nào mô phỏng không qua sẽ dừng trước khi ký, không mất tiền.

Thành công thì trạng thái hiển thị **Đã lên chuỗi**, bên dưới liệt kê approve, bán và phí dịch vụ từng ví; mã có thể nhấp 「Trình duyệt khối」để xem.

## Kết quả và lưu ý

* Nhiều địa chỉ bán cùng khối, giảm tác động lên giá của một lệnh lớn; đây là giảm tác động, không bảo đảm bán được giá cao nhất.
* Phí dịch vụ thu theo bậc địa chỉ, ví thứ 1 trả chung; mỗi ví để thêm Gas.
* Khóa riêng chỉ ký cục bộ, không tải lên máy chủ; dùng ví mới chuyên dụng, bán xong thay ngay.
* Mô phỏng không qua thì không lên chuỗi, không trừ phí dịch vụ; sửa số dư, approve hoặc báo giá theo hướng dẫn trên trang.
* Tối đa 46 ví; trang hỗ trợ mạng chính và testnet, thao tác chính thức lấy mạng chính làm chuẩn.

## Câu hỏi thường gặp

### Q: Chọn FOUR, V2 hay V3?

**A:** Xem thanh khoản token ở đâu: còn sàn nội bộ FOUR chọn FOUR; đã tốt nghiệp PancakeSwap V2 chọn SWAP(V2); pool thanh khoản tập trung V3 chọn SWAP(V3).

### Q: Xác định Fee Tier V3 thế nào?

**A:** Vào PancakeSwap mở pool của token, xem mức phí (0.01% / 0.05% / 0.25% / 1%) và chọn cùng mức trên trang. Chọn sai thường biểu hiện là 「không đọc được báo giá」.

### Q: Phí dịch vụ tính thế nào?

**A:** Từ 10 địa chỉ trở xuống 0.008 BNB/địa chỉ, trên 10 địa chỉ tính 0.005 BNB/địa chỉ, ví thứ 1 trả chung; mỗi ví để thêm khoảng 0.001 BNB Gas.

### Q: Khóa riêng có an toàn không?

**A:** Khóa riêng chỉ ký cục bộ, không tải lên máy chủ. Nên dùng ví mới chuyên dụng và thay ngay sau khi bán.

### Q: Vì sao có giao dịch approve?

**A:** Khi ví chưa approve token cho route tương ứng, hệ thống tự approve trước rồi bán; cả approve và bán đều hiện trong danh sách kết quả.
