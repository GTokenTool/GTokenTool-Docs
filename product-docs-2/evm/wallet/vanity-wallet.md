---
description: "Quét khóa riêng ngay trên máy để tạo ví EVM thường có đuôi 8888 dễ nhớ."
---

# Ví vanity

Ví vanity liên tục sinh khóa riêng, tính địa chỉ, so khớp đến khi địa chỉ có tiền tố hoặc hậu tố mong muốn (đuôi 8888 phổ biến nhất) thì dừng. Đây là ví EVM thường, không có quyền thêm, nhập trực tiếp vào MetaMask là dùng được.

## Chuẩn bị

1. Trang công cụ ví EVM: [https://www.gtokentool.com/wallet/vanity?chainId=56](https://www.gtokentool.com/wallet/vanity?chainId=56).
2. Tiền tố hoặc hậu tố mong muốn. Hệ hex chỉ có `0-9` và `a-f`, ví dụ `8888`, `6666`, `abcd`.
3. Càng nhiều ký tự quét càng chậm: 3 ký tự khoảng vài giây, 4 ký tự khoảng nửa phút, 5 ký tự có thể hơn mười phút.

## Các bước thao tác

### 1. Điền tiền tố hoặc hậu tố

Mở trang, điền ký tự mong muốn vào 「Hậu tố」; cần tiền tố thì điền 「Tiền tố (tùy chọn)」, không kèm `0x`.

<figure><img src="../../.gitbook/assets/en-wallet-vanity-form.png" alt=""><figcaption><p>Điền tiền tố / hậu tố rồi bắt đầu quét</p></figcaption></figure>

### 2. Bắt đầu quét

Nhấp `Bắt đầu quét`, trình duyệt liên tục sinh khóa riêng và so khớp địa chỉ ngay trên máy. Trong lúc quét cứ để chạy, đừng đóng trang.

### 3. Lưu địa chỉ và khóa riêng

Địa chỉ trúng tiền tố/hậu tố sẽ dừng lại, trang hiển thị địa chỉ và khóa riêng. Nhấp `Sao chép khóa riêng` hoặc `Tải sao lưu`, lưu ngoại tuyến ngay.

<figure><img src="../../.gitbook/assets/en-wallet-vanity-result.png" alt=""><figcaption><p>Trúng điều kiện thì hiển thị địa chỉ và khóa riêng</p></figcaption></figure>

## Kết quả và lưu ý

* Ví vanity là ví EVM thường, không quyền thêm; chỉ là địa chỉ dễ nhớ, dễ nhận.
* Khóa riêng chỉ sinh trên máy, không tải lên máy chủ; nhưng nằm trên thiết bị này tức là nằm trên thiết bị này.
* Không gửi khóa riêng qua ứng dụng chat; máy công cộng dùng xong xóa dữ liệu trình duyệt.
* Ví vanity thường dùng làm ví bot hoặc ví đốt; tiền dài hạn để trên ví lạnh.

## Câu hỏi thường gặp

### Q: Ví vanity có an toàn không?

**A:** Khóa riêng sinh trên máy, giống ví bạn tự tạo; xuất xong lưu ngoại tuyến, dùng như ví nóng.

### Q: Hậu tố 4 ký tự quét bao lâu?

**A:** Tùy tổ hợp ký tự, có thể vài giây đến vài chục phút. Bắt đầu rồi cứ để nó quét, đừng làm mới liên tục.

### Q: Dùng làm ví chính được không?

**A:** Được, nhưng ví vanity thường dùng cho bot hoặc ví nhỏ; tiền dài hạn nên để ví lạnh.

### Q: Tạo nhiều ví một lần được không?

**A:** Được; dùng 「Tạo ví hàng loạt」để sinh một loạt địa chỉ và khóa riêng.
