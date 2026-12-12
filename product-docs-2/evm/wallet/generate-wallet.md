---
description: "Tạo nhiều ví EVM mới (địa chỉ + khóa riêng) ngay trên trình duyệt; sao chép hoặc tải CSV."
---

# Tạo ví hàng loạt

Tạo ví hàng loạt cho bạn một loạt địa chỉ hoàn toàn mới, mỗi địa chỉ một cặp khóa riêng + địa chỉ độc lập, có thể sao chép cả loạt hoặc tải thành bảng dùng dần. Toàn bộ chạy trong trình duyệt: không kết nối ví, không phát sinh giao dịch on-chain, không thu phí. Ngược lại, khóa riêng chỉ sinh trên thiết bị này, trang không có tùy chọn mã hóa, sinh xong phải xuất và lưu ngay.

## Chuẩn bị

1. Trang công cụ ví: [https://www.gtokentool.com/wallet/generate?chainId=56](https://www.gtokentool.com/wallet/generate?chainId=56).
2. Xác định số lượng cần tạo: chỉ nhập số nguyên từ 1 trở lên, trang không đặt giới hạn; nhập quá nhiều bảng sẽ rất dài, nên tạo theo lô.
3. Chuẩn bị nơi lưu ngoại tuyến: thư mục máy hoặc trình quản lý mật khẩu. Không gửi khóa riêng qua ứng dụng chat.
4. Đây là ví nóng mới tạo, chỉ để tiền dùng ngay; tạo không thu phí, chỉ khi nạp coin vào địa chỉ mới cần Gas.

## Các bước thao tác

### 1. Điền số lượng tạo

Mở trang, điền “Số lượng tạo”trong thẻ “Tạo ví hàng loạt”. Ô nhập chỉ nhận số nguyên, tối thiểu 1; không điền hoặc điền 0 sẽ báo đỏ và nút “Tạo”cũng bị chặn.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-form.png" alt=""><figcaption><p>Điền số lượng; khi chưa tạo, “Sao chép tất cả”và “Tải bảng khóa riêng”bị xám</p></figcaption></figure>

### 2. Nhấp tạo, nhận địa chỉ và khóa riêng

Nhấp “Tạo”, trình duyệt sinh số ví tương ứng ngay trên máy; mỗi dòng hiển thị địa chỉ và khóa riêng, bên phải có “Sao chép khóa riêng”. Khóa riêng không qua máy chủ nên tốc độ chỉ phụ thuộc thiết bị.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-result.png" alt=""><figcaption><p>Kết quả: mỗi dòng một ví, địa chỉ trên, khóa riêng dưới (khóa trong ảnh đã che)</p></figcaption></figure>

### 3. Xuất sao lưu

Xuất ngay sau khi tạo, hai cách:

* **Sao chép tất cả**: sao chép toàn bộ ví theo dòng “khóa riêng,địa chỉ”vào clipboard.
* **Tải bảng khóa riêng**: tải `wallets-N.csv`, tiêu đề “khóa riêng,địa chỉ”, mở bằng Excel / WPS là hai cột.

Nhấp xong trang hiện thông báo xác nhận đã sao chép hoặc đã tải. Kết quả chỉ tồn tại trong trang hiện tại; làm mới hoặc đóng trang là danh sách trống, hãy xuất trước rồi làm việc khác.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-toast.png" alt=""><figcaption><p>Thông báo sau khi nhấp “Sao chép tất cả”</p></figcaption></figure>

Cuối trang còn khối nhắc an toàn: khóa riêng chỉ sinh trên máy, không tải lên, nhưng nằm trên thiết bị này tức là nằm trên thiết bị này.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-security.png" alt=""><figcaption><p>Nhắc an toàn cuối trang</p></figcaption></figure>

## Kết quả và lưu ý

* Tạo là có khóa riêng, nền tảng không lưu; làm mới hoặc đóng trang là danh sách trống, không tìm lại được, phải xuất ngay.
* Không có mật khẩu hay tùy chọn mã hóa: văn bản sao chép và CSV tải về đều là bản rõ, đừng để ổ đồng bộ, đừng gửi ứng dụng chat.
* Không kết nối ví, không thu phí, không gửi giao dịch on-chain; chỉ khi nạp coin vào các địa chỉ này mới cần Gas.
* Đây là ví EVM thường: cùng một khóa riêng dùng được trên BNB Chain, Ethereum, Base, Arbitrum… và nhập trực tiếp vào MetaMask.
* Số lượng không giới hạn, nhưng tạo quá nhiều một lần sẽ rất dài; chia lô hợp lý ổn định hơn.
* Địa chỉ mới dùng để nhận coin hoặc chạy bot thì thử lượng nhỏ trước, xác nhận nhập khóa riêng và sao lưu đều ổn rồi mới tăng.

## Câu hỏi thường gặp

### Q: Tạo ví có thu phí không?

**A:** Không. Sinh cục bộ trong trình duyệt, không giao dịch on-chain, không phí dịch vụ nền tảng.

### Q: Khóa riêng có tải lên máy chủ không?

**A:** Không. Khóa riêng chỉ sinh và hiển thị trên máy; file xuất do trình duyệt lưu trực tiếp về thiết bị.

### Q: Làm mới trang ví còn không?

**A:** Không. Kết quả chỉ lưu trong trang hiện tại; làm mới hoặc đóng tab là trống, nên tạo xong phải “Sao chép tất cả”hoặc “Tải bảng khóa riêng”ngay.

### Q: Ví tạo có nhập được vào MetaMask không?

**A:** Được. Đây là ví EVM thường, nhập bằng khóa riêng, không khác ví tạo thủ công.

### Q: Hỗ trợ những chuỗi nào?

**A:** Cùng một khóa riêng dùng được trên mọi chuỗi EVM: BNB Chain, Ethereum, Base, Arbitrum, Polygon… không cần tạo riêng từng chuỗi.

### Q: Một lần tạo bao nhiêu ví?

**A:** Ô nhập chỉ giới hạn “tối thiểu 1”, số lượng không giới hạn. Thực tế bảng càng dài càng khó đối chiếu, nên mỗi lô vài chục đến vài trăm, xuất một lô rồi tạo lô tiếp.
