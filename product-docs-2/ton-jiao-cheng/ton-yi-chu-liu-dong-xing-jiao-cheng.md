---
description: Rút thanh khoản khỏi pool STON.fi, đổi LP theo phần vốn để nhận lại hai loại tài sản.
---

# Hướng dẫn rút thanh khoản TON

Công cụ rút thanh khoản dùng để rút vốn khỏi pool STON.fi: chọn vị thế LP đang giữ trong ví, đặt tỷ lệ rút, xác nhận là pool trả lại đồng cơ sở và đồng định giá theo phần LP của bạn. Hỗ trợ thao tác một ví, cũng hỗ trợ nhập nhiều ví để rút hàng loạt.

Phí dịch vụ nền tảng là **2 TON/thao tác ví**, Gas on-chain trả riêng.

## Chuẩn bị

1. Ví đang giữ LP, hoặc private key/cụm từ khôi phục để nhập.
2. Xác nhận pool và số LP cần rút; LP xem được trong danh sách token hoặc trên STON.fi.
3. Phí dịch vụ nền tảng 2 TON/thao tác ví, Gas on-chain trả riêng.
4. Rút pool trả lại hai loại tài sản theo trạng thái pool lúc thực thi on-chain, số lượng thực tế có thể hơi khác bản xem trước.

## Các bước thao tác

### 1. Mở trang rút thanh khoản

Mở trang: [https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove)

Đầu trang chọn chế độ thao tác:

* **Thao tác bằng ví**: dùng ví đã kết nối, mỗi bước ký một lần;
* **Thao tác bằng private key**: nhập private key hoặc cụm từ khôi phục, ký tại máy, phù hợp rút hàng loạt nhiều ví.

<figure><img src="../.gitbook/assets/ton-liq-remove-open-2026-12.png" alt="Rút thanh khoản"><figcaption><p>Trang rút thanh khoản</p></figcaption></figure>

### 2. Tìm vị thế LP và chọn

Kết nối hoặc nhập ví xong, nhấp 「Làm mới」, trang liệt kê trong 「Thanh khoản của tôi」các pool mà địa chỉ đang giữ, số dư LP, tỷ trọng LP và giá trị ước tính. Kiểm tra đúng pool rồi nhấp 「Chọn」.

<figure><img src="../.gitbook/assets/ton-liq-remove-list-2026-12.png" alt="Vị thế LP"><figcaption><p>Khung đỏ: chọn vị thế LP cần rút</p></figcaption></figure>

### 3. Đặt tỷ lệ rút

Có thể chọn **25%, 50%, 75%, 100%**, hoặc nhập số LP tùy chỉnh. Trang sẽ hiển thị số đồng cơ sở và đồng định giá dự kiến được trả lại.

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="Tỷ lệ rút"><figcaption><p>Khung đỏ: chọn 100% hoặc nhập tỷ lệ tùy chỉnh</p></figcaption></figure>

### 4. Ký và kiểm tra

Nhấp 「Rút pool từ N ví」và xác nhận giao dịch trong ví. Xong thì kiểm tra số dư hai loại token trong ví và đối chiếu kết quả trên trình duyệt khối TON.

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="Nút rút pool"><figcaption><p>Khung đỏ: kiểm tra rồi nhấp 「Rút pool từ 1 ví」</p></figcaption></figure>

## Kết quả và lưu ý

* Ví xác nhận xong, LP bị đốt, pool trả lại hai loại tài sản theo dự trữ hiện tại và phần LP của bạn, nghĩa là rút xong.
* Phí dịch vụ nền tảng 2 TON/thao tác ví, Gas on-chain trả riêng; nhiều ví thì ký riêng và tính phí riêng.
* Số lượng thực nhận do trạng thái pool lúc thực thi on-chain quyết định, có thể hơi khác bản xem trước, gồm cả yếu tố tổn thất tạm thời.
* Rút pool không thể hoàn tác; kiểm tra pool, số LP và tỷ lệ rút trước khi ký.

## Câu hỏi thường gặp

### Q: Rút pool có trả lại cả hai loại token không?

**A:** Có. Sau khi đốt LP, pool trả lại đồng cơ sở và đồng định giá theo dự trữ hiện tại và phần LP của bạn, số lượng thực tế lấy theo kết quả thực thi on-chain.

### Q: Rút pool có thêm rủi ro giá không?

**A:** Có. Tỷ lệ của pool thay đổi theo giao dịch, khi rút sẽ quyết toán theo tỷ lệ lúc đó, có thể gồm tổn thất tạm thời; bản xem trước chỉ là ước tính.

### Q: Nhiều ví thì rút pool thế nào?

**A:** Chuyển sang 「Thao tác bằng private key」, nhập private key hoặc cụm từ khôi phục của nhiều ví, chọn tỷ lệ rút rồi ký lần lượt; mỗi ví tính phí riêng.

### Q: Rút pool thu bao nhiêu phí dịch vụ?

**A:** Phí dịch vụ nền tảng 2 TON/thao tác ví, Gas on-chain trả riêng, lấy theo số tiền hiển thị ở trang xác nhận của ví.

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
