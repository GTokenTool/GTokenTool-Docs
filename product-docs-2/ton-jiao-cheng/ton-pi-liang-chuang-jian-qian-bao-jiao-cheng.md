---
description: Tạo hàng loạt địa chỉ và private key ví TON V4R2 ngay trên trình duyệt rồi xuất Excel.
---

# Hướng dẫn tạo ví TON hàng loạt

Công cụ tạo ví hàng loạt dùng để tạo nhiều địa chỉ và private key ví TON một lần: điền số lượng, nhấp 「Tạo ví」, cặp khóa được tạo ngay trên trình duyệt, quá trình tạo hiển thị tiến độ thời gian thực, dừng được bất cứ lúc nào, kết quả xuất cả bảng ra Excel. Phù hợp để chuẩn bị ví phụ trước khi gửi hàng loạt hoặc thu gom hàng loạt.

Số lượng tạo không có giới hạn 500; tạo lần nữa sẽ thay bảng hiện tại bằng lô mới chứ không cộng dồn. Ví mới có số dư ban đầu 0 TON, phải nạp TON vào mới phát được giao dịch.

## Chuẩn bị

1. Nên ngắt mạng trước rồi mới tạo ví, giảm rủi ro lộ private key trong môi trường có mạng.
2. Xác định số lượng cần tạo; không có giới hạn cố định, nên chạy thử lô nhỏ trước, vài nghìn ví có thể chia nhiều lượt và xuất riêng từng lượt.
3. Chuẩn bị nơi lưu ngoại tuyến (USB, máy tính không nối mạng…), Excel xuất ra là văn bản rõ.
4. Hiểu rằng tệp xuất chính là quyền kiểm soát ví: ai có tệp là dùng được tài sản trong các địa chỉ đó.

## Các bước thao tác

### 1. Mở trang tạo ví hàng loạt

Mở trang: [https://ton.gtokentool.com/send?tab=2](https://ton.gtokentool.com/send?tab=2)

Trang không cần kết nối ví, chỉ cần điền số lượng là tạo được.

<figure><img src="../.gitbook/assets/ton-batch-wallets-open-2026-12.png" alt="Trình tạo ví"><figcaption><p>Lối vào trình tạo ví</p></figcaption></figure>

### 2. Điền số lượng cần tạo

Trong 「Nhập số lượng」điền số ví muốn tạo. Không có giới hạn 500; càng nhiều thì tạo càng lâu.

<figure><img src="../.gitbook/assets/ton-batch-wallets-count-2026-12.png" alt="Nhập số lượng cần tạo"><figcaption><p>Điền số lượng vào ô nhập (khung đỏ)</p></figcaption></figure>

### 3. Nhấp tạo ví

Nhấp 「Tạo ví」, trang hiển thị 「Đang tạo x / tổng」và thanh tiến độ, bảng cập nhật mỗi 25 ví. Trong lúc tạo có thể nhấp 「Dừng」bất cứ lúc nào, các ví đã tạo vẫn được giữ.

<figure><img src="../.gitbook/assets/ton-batch-wallets-progress-2026-12.png" alt="Tiến độ tạo"><figcaption><p>Khung đỏ: tiến độ và nút 「Dừng」; bên dưới là các ví đã tạo</p></figcaption></figure>

Tạo xong, bảng liệt kê địa chỉ và private key (cụm từ khôi phục) của từng ví, bước tiếp theo là xuất Excel.

### 4. Xuất Excel và lưu ngoại tuyến

Nhấp 「Xuất Excel」để xuất toàn bộ số ví vừa tạo. Tệp xuất chứa địa chỉ và private key, là thông tin nhạy cảm dạng văn bản rõ, hãy lưu ở nơi ngoại tuyến, không để trên ổ đám mây, lịch sử chat hay kho công khai.

Nếu chuẩn bị tạo lô tiếp theo, hãy xuất lô hiện tại trước; lô mới sẽ thay bảng hiện tại chứ không cộng dồn.

<figure><img src="../.gitbook/assets/ton-batch-wallets-export-2026-12.png" alt="Xuất Excel"><figcaption><p>Khung đỏ: tạo xong nhấp 「Xuất Excel」</p></figcaption></figure>

## Kết quả và lưu ý

* Bảng hiện địa chỉ và private key, và xuất được Excel là tạo xong.
* Số lượng không có giới hạn cố định; tạo lần nữa sẽ thay bảng hiện tại chứ không cộng dồn. Số lượng lớn nên chia nhiều lượt, mỗi lượt xuất Excel trước.
* Private key chỉ được tạo và lưu tại máy, trang không tải lên; vẫn nên ngắt mạng khi tạo và lưu tệp xuất trên thiết bị ngoại tuyến.
* Ví mới không có TON và chưa có tài khoản on-chain; phải nạp TON vào mới gửi giao dịch hay thu gom tài sản được.

## Câu hỏi thường gặp

### Q: Ví tạo ra có thật thuộc về tôi không?

**A:** Có. Private key được tạo ngay trên trình duyệt, ai giữ private key là kiểm soát ví; nền tảng không lưu private key của bạn.

### Q: Mất tệp xuất có lấy lại được không?

**A:** Không. Tệp xuất là chứng từ duy nhất để phục hồi các ví này, mất là không lấy lại được, hãy sao lưu ngoại tuyến.

### Q: Một lần tạo được bao nhiêu ví?

**A:** Không có giới hạn 500; thực tế tạo được bao nhiêu phụ thuộc trình duyệt và thiết bị. Nên chạy thử lô nhỏ trước, vài nghìn ví có thể chia nhiều lượt và xuất Excel riêng từng lượt.

### Q: Ví mới có sẵn số dư không?

**A:** Không. Ví mới ban đầu 0 TON, phải chuyển TON từ ví khác vào mới phát được giao dịch.

### Q: Private key có bị tải lên máy chủ không?

**A:** Không. Quá trình tạo diễn ra trên trình duyệt, private key không bị tải lên; nhưng tệp xuất là văn bản rõ, hãy tự bảo quản cẩn thận.

## Kết nối GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Cộng đồng Telegram**: [Tham gia nhóm chính thức](https://t.me/gtokentool)
* **Twitter (X)**: [Theo dõi tin mới nhất](https://x.com/gtokentool)
* **Tài liệu chính thức**: [Xem tài liệu GitBook](https://docs.gtokentool.com/)
* **Mã nguồn mở**: [Truy cập kho GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video hướng dẫn**: [Đăng ký kênh YouTube](https://www.youtube.com/@GTokenTool)

> **Cảnh báo rủi ro và miễn trừ trách nhiệm**
>
> GTokenTool bảo lưu quyền sửa đổi, thay đổi hoặc hủy bỏ thông báo này bất cứ lúc nào theo toàn quyền quyết định của mình vì bất kỳ lý do gì, không cần thông báo trước.
>
> Thông tin trên chỉ mang tính tham khảo; GTokenTool không đưa ra bất kỳ khuyến nghị hay bảo đảm nào về bất kỳ tài sản ảo, sản phẩm hoặc hoạt động khuyến mại nào trên nền tảng. Giá tài sản ảo biến động rất mạnh, đầu tư và giao dịch tài sản ảo có rủi ro rất lớn. **Hãy đầu tư thận trọng.**
