---
description: "Chuyển coin gốc và token từ nhiều ví cũ sang địa chỉ mới một lần: token trước, coin chính cuối."
---

# Di chuyển tài sản ví

Di chuyển tài sản ví chuyển token và coin chính trong ví cũ sang địa chỉ mới: quét tài sản, kiểm tra danh sách rồi xác nhận chuyển. Coin chính chuyển cuối và chừa đủ Gas.

## Chuẩn bị

1. Trang công cụ ví EVM: [https://www.gtokentool.com/wallet/migrate?chainId=56](https://www.gtokentool.com/wallet/migrate?chainId=56).
2. Khóa riêng ví nguồn, mỗi dòng một khóa, có thể chuyển nhiều ví cũ một lần.
3. Địa chỉ đích: tài sản mọi ví nguồn dồn về đây.
4. Ví nguồn chỉ còn token, không có coin chính thì chuẩn bị ví trả Gas hộ.
5. Phí dịch vụ: mỗi token 0.0001 BNB, thêm Gas on-chain.

## Các bước thao tác

### 1. Điền khóa riêng ví nguồn và địa chỉ đích

Trong 「Khóa riêng ví nguồn」mỗi dòng một khóa; trong 「Địa chỉ đích」điền địa chỉ ví mới. Địa chỉ sao chép từ trang rút tiền Binance không có `0x` vẫn dán được.

<figure><img src="../../.gitbook/assets/en-wallet-migrate-form.png" alt=""><figcaption><p>Điền khóa riêng ví nguồn và địa chỉ đích</p></figcaption></figure>

### 2. Bật trả Gas hộ khi cần

Ví nguồn chỉ còn token, không có coin chính trả Gas thì bật 「Ví trả Gas hộ ứng trước」. Ví trả hộ chỉ ứng cho ví nguồn một lượng coin chính vừa đủ; ví nguồn tự ký gửi, khóa riêng không giao cho bên trả hộ.

### 3. Đặt điều kiện quét và quét

* **Chỉ chuyển giá trị ≥ (U)**: 0 là chuyển hết; token không có báo giá không tham gia lọc.
* **Để lại cho ví nguồn bao nhiêu BNB**: 0 là không giữ; muốn giữ tiền lẻ thì điền.
* **Bổ sung hợp đồng token**: token quét sót có thể dán địa chỉ hợp đồng để thêm.
* **Bao gồm token rủi ro cao**: mặc định không chuyển coin rác airdrop và token không bán được; bật thì chuyển hết.

Nhấp 「Quét tài sản」, trang liệt kê token, số dư, độ chính xác và phí dịch vụ.

<figure><img src="../../.gitbook/assets/en-wallet-migrate-scan.png" alt=""><figcaption><p>Quét xong kiểm tra danh sách tài sản</p></figcaption></figure>

### 4. Kiểm tra và di chuyển

Xác nhận từng tài sản cần chuyển; token rủi ro cao mặc định loại trừ, xác nhận rồi tích lại. Xác nhận xong ký theo hướng dẫn; token trước, coin chính cuối.

## Kết quả và lưu ý

* Mỗi tài sản một giao dịch, phí dịch vụ thu theo số token; coin gốc chuyển cuối để các lệnh trước đủ Gas.
* Quét liệt kê token địa chỉ từng tiếp xúc, sau đó từng mục kiểm tra on-chain; sót có thể bổ sung hợp đồng tay.
* Khóa riêng chỉ ký cục bộ trong trình duyệt, không tải lên; dùng ví chuyên di chuyển, xong thay ngay.
* Token rủi ro cao mặc định không chuyển; token không chắc thì thử lượng nhỏ trước.

## Câu hỏi thường gặp

### Q: Tài sản được phát hiện thế nào?

**A:** Dịch vụ chỉ mục trả về token địa chỉ từng tiếp xúc, danh sách kiểm tra từng mục on-chain; sót có thể dán địa chỉ hợp đồng bổ sung.

### Q: Chọn được token cần di chuyển không?

**A:** Được, mỗi dòng đều tích được; token rủi ro cao mặc định loại trừ, xác nhận rồi tích lại.

### Q: Một lệnh hay nhiều lệnh?

**A:** Mỗi tài sản một lệnh, phí dịch vụ theo số token; coin gốc chuyển cuối.

### Q: Ví nguồn không có BNB trả Gas thì sao?

**A:** Bật 「Ví trả Gas hộ ứng trước」, dùng một ví có tiền ứng cho ví nguồn lượng coin chính vừa đủ.
