---
description: "Gửi token từ một địa chỉ đến nhiều người nhận cùng lúc. Hỗ trợ nhập CSV, phân bổ đều hoặc biến đổi; nhiều lần chuyển trong một giao dịch, tiết kiệm tới 90% Gas."
---

# Chuyển khoản / airdrop hàng loạt

Công cụ chuyển khoản hàng loạt dành cho nhà phát triển và dự án cần phân phối token tần suất cao, số lượng lớn. Giao diện gọn cho phép hoàn tất từ nhập địa chỉ đến xác nhận chuyển trong khoảng một phút.

## Video hướng dẫn

{% embed url="https://youtu.be/_h8hc6uVms8" %}

## Chuẩn bị

* Kết nối ví và xác nhận mạng; trong ví có coin gốc trả Gas và phí dịch vụ.
* Chuẩn bị tài sản cần gửi: để trống địa chỉ token là gửi coin gốc, hoặc điền địa chỉ ERC-20 / BEP-20.
* Chuẩn bị địa chỉ và số tiền: file CSV / TXT, hoặc dán trực tiếp “địa chỉ,số tiền”mỗi dòng một bản ghi.
* Phí dịch vụ 0.01 coin gốc / 200 địa chỉ một lô, thu theo lô.

## Các bước thao tác

### 1. Kết nối ví

Mở [Airdrop hàng loạt](https://gtokentool.com/sendertoken?chainId=56), kết nối ví và xác nhận mạng.

<figure><img src="../.gitbook/assets/en-batch2-send-connect.png" alt=""><figcaption><p>Kết nối ví và xác nhận mạng</p></figcaption></figure>

### 2. Điền đối tượng và danh sách airdrop

Để trống địa chỉ token là gửi coin gốc; điền địa chỉ ERC-20 sẽ approve tổng một lần trước. Địa chỉ và số tiền có thể upload CSV/TXT hoặc dán trực tiếp, mỗi dòng một bản ghi.

<figure><img src="../.gitbook/assets/en-batch2-send-list.png" alt=""><figcaption><p>Điền địa chỉ và số tiền, bên phải hiển thị số dòng hợp lệ</p></figcaption></figure>

### 3. Kiểm tra phí dịch vụ và gửi

Trên 200 địa chỉ sẽ tự chia lô, phí dịch vụ thu theo lô; kiểm tra số tiền rồi nhấp gửi và xác nhận từng lô trong ví.

<figure><img src="../.gitbook/assets/en-batch2-send-submit.png" alt=""><figcaption><p>Kiểm tra phí dịch vụ rồi gửi</p></figcaption></figure>

## Kết quả và lưu ý

* Mỗi lô tối đa 200 địa chỉ; vượt sẽ tự chia lô, mỗi lô xác nhận một lần.
* ERC-20 chỉ approve một lần ở lô đầu, các lô sau dùng lại; coin gốc không cần approve.
* Phí dịch vụ thu theo lô, không phụ thuộc số địa chỉ; Gas trả riêng.
* Trước khi gửi sẽ kiểm tra địa chỉ và số tiền; sai định dạng sẽ được đánh dấu trước khi thanh toán.

## Câu hỏi thường gặp

### Q: Chuyển khoản hàng loạt là gì?

**A:** Gửi token đến nhiều địa chỉ cùng lúc, hiệu quả và tiết kiệm Gas.

### Q: Phí tính thế nào?

**A:** Mỗi 200 địa chỉ cần 0.01 BNB, rẻ hơn chuyển từng lệnh.

### Q: Gửi BNB được không?

**A:** Hỗ trợ chuyển hàng loạt cả token và BNB.

### Q: Gửi thất bại có hoàn lại không?

**A:** Số tiền thất bại tự hoàn lại; phần đã thành công không thu hồi.

