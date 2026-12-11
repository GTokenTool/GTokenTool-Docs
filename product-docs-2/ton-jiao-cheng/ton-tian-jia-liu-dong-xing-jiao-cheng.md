---
description: Thêm thanh khoản vào pool STON.fi đã có, phía còn lại tự khớp theo tỷ lệ pool.
---

# Hướng dẫn thêm thanh khoản TON

Công cụ thêm thanh khoản dùng để bơm vào pool STON.fi **đã tồn tại**: chọn cặp giao dịch, nhập số lượng một bên, trang tự khớp bên còn lại theo tỷ lệ hiện tại của pool, xác nhận là nhận được LP. Phù hợp để tăng vị thế sau khi pool đã được tạo.

Phí dịch vụ nền tảng là **2 TON/thao tác ví**, Gas on-chain trả riêng; hỗ trợ kết nối ví, cũng hỗ trợ nhập private key hoặc cụm từ khôi phục để ký tại máy.

## Chuẩn bị

1. Ví Tonkeeper ([Hướng dẫn cài ví Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), hoặc private key/cụm từ khôi phục để nhập.
2. Pool mục tiêu đã tồn tại và bạn biết cặp giao dịch cần thêm (ví dụ TON / USD₮).
3. Trong ví có TON và Jetton tương ứng, chuẩn bị hai bên theo tỷ lệ của pool.
4. Phí dịch vụ nền tảng 2 TON/thao tác ví, Gas on-chain trả riêng.

## Các bước thao tác

### 1. Mở trang thêm thanh khoản

Mở trang: [https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="Thêm thanh khoản"><figcaption><p>Trang thêm thanh khoản</p></figcaption></figure>

### 2. Chọn cặp giao dịch

Trong 「Chọn cặp giao dịch」xác nhận đồng cơ sở và đồng định giá, rồi chọn pool STON.fi tương ứng.

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="Chọn cặp giao dịch"><figcaption><p>Khung đỏ: xác nhận cặp giao dịch như TON / USD₮</p></figcaption></figure>

### 3. Đặt số lượng nạp

Trong 「Đặt số lượng nạp」điền số lượng một bên:

* **Tính tự động**: điền một bên, bên còn lại tự khớp theo tỷ lệ hiện tại của pool;
* **Nhập thủ công**: điền cả hai bên, nếu tỷ lệ lệch nhiều so với pool trang sẽ cảnh báo.

Sau khi thêm, bạn nhận LP token theo phần vốn của mình.

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="Đặt số lượng nạp"><figcaption><p>Khung đỏ: điền số lượng ở phía TON hoặc USD₮</p></figcaption></figure>

### 4. Kiểm tra bản xem trước giao dịch

「Xem trước giao dịch」bên phải hiển thị số lượng hai bên lần này, LP dự kiến nhận, tỷ trọng LP sau khi thêm, trượt giá, phí dịch vụ và Gas mạng.

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="Xem trước giao dịch"><figcaption><p>Xem trước giao dịch: số lượng nạp, LP dự kiến, trượt giá và phí dịch vụ</p></figcaption></figure>

### 5. Thêm thanh khoản

Nhấp 「Thêm thanh khoản」và xác nhận giao dịch trong ví. Chờ lên chuỗi xong, LP vào ví của bạn và dự trữ hai bên của pool tăng theo.

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="Nút thêm thanh khoản"><figcaption><p>Khung đỏ: kết nối ví rồi nhấp 「Thêm thanh khoản」</p></figcaption></figure>

## Kết quả và lưu ý

* Ví xác nhận xong, trang hiển thị giao dịch thành công và số LP là thêm xong; có thể đối chiếu trên STON.fi hoặc trình duyệt khối TON.
* Tài sản hai bên khớp theo tỷ lệ hiện tại của pool; chỉ điền một bên thì bên còn lại do trang tự tính.
* Phí dịch vụ nền tảng 2 TON/thao tác ví, Gas on-chain trả riêng; cụ thể lấy theo trang và trang xác nhận của ví.
* Giá trị LP sau khi thêm thay đổi theo tỷ lệ tài sản trong pool, gồm cả yếu tố tổn thất tạm thời; lợi nhuận phí thể hiện trong giá trị LP.

## Câu hỏi thường gặp

### Q: Số lượng hai bên có phải bằng giá trị nhau không?

**A:** Trang tự khớp bên còn lại theo tỷ lệ hiện tại của pool để giá trị hai bên xấp xỉ bằng nhau; nhập thủ công lệch nhiều thì trang sẽ cảnh báo.

### Q: Thêm thanh khoản thu bao nhiêu phí dịch vụ?

**A:** Phí dịch vụ nền tảng 2 TON/thao tác ví, Gas on-chain trả riêng, lấy theo số tiền hiển thị ở trang xác nhận của ví.

### Q: Thêm xong rút ra thế nào?

**A:** Dùng [Hướng dẫn rút thanh khoản TON](https://docs.gtokentool.com/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng), chọn vị thế LP và tỷ lệ rút là đổi lại được tài sản hai bên.

### Q: Lợi nhuận đến từ đâu?

**A:** Từ phí giao dịch của pool, thể hiện ở việc giá trị LP token tăng lên; trang không hiển thị riêng lợi nhuận hằng ngày.

### Q: Có thêm thanh khoản cho nhiều ví được không?

**A:** Được. Trang hỗ trợ thao tác bằng ví và bằng private key, nhập nhiều ví thì mỗi ví ký riêng và tính phí riêng.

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
