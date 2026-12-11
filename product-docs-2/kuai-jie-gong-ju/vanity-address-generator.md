---
description: "Công cụ địa chỉ vanity hợp đồng: quét salt CREATE2 để địa chỉ có tiền tố/hậu tố chỉ định, xem trước khi triển khai"
---

# Công cụ địa chỉ vanity hợp đồng

Gợi ý: hãy cài tiện ích MetaMask trước, hướng dẫn: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

## Chuẩn bị

* Địa chỉ ví sẽ triển khai hợp đồng và tham số factory (theo hiển thị trên trang).
* Xác định tiền tố hoặc hậu tố địa chỉ mong muốn.
* Quét vanity tính cục bộ, không thu phí.

## Các bước thao tác

### 1. Vào công cụ và kết nối ví

Mở [Công cụ địa chỉ vanity hợp đồng](https://gtokentool.com/tool/vanity?chainId=56), kết nối ví và xác nhận mạng.

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>Kết nối ví rồi vào công cụ địa chỉ vanity</p></figcaption></figure>

### 2. Đặt tiền tố/hậu tố và quét

Điền tiền tố hoặc hậu tố địa chỉ mong muốn, nhấp bắt đầu quét; quét tính cục bộ, không thu phí.

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption></figcaption></figure>

### 3. Sao chép Bytecode để triển khai

Quét được địa chỉ ưng ý thì sao chép Bytecode trang đưa và dùng trong công cụ triển khai (triển khai vẫn trả Gas).

## Kết quả và lưu ý

* Công cụ quét salt CREATE2 để sinh địa chỉ hợp đồng có tiền tố/hậu tố chỉ định; chỉ ảnh hưởng địa chỉ, không đổi logic hợp đồng.
* Quét tính cục bộ, không thu phí nền tảng; điều kiện càng dài, quét càng lâu.
* Tìm được kết quả thì điền salt / địa chỉ trở lại trang tạo hợp đồng tương ứng rồi triển khai.
* Điều kiện quá dài không quét ra thì rút ngắn tiền tố/hậu tố hoặc đổi điều kiện.

## Câu hỏi thường gặp

### Q: Công cụ vanity có thu phí không?

**A:** Miễn phí, chỉ dùng tính toán cục bộ.

### Q: Đặt được cả tiền tố và hậu tố không?

**A:** Theo trường trang hỗ trợ; điều kiện càng dài, quét càng lâu.

### Q: Sinh xong dùng thế nào?

**A:** Điền salt / địa chỉ kết quả trở lại trang tạo hợp đồng tương ứng.

### Q: Có chắc quét ra không?

**A:** Điều kiện càng dài càng khó; không ra thì rút ngắn tiền tố/hậu tố hoặc đổi điều kiện.
