---
description: Thêm thanh khoản cho token TON trên STON.fi, các bước đầy đủ để tạo LP Token.
---

# Hướng dẫn tạo token thanh khoản trên STON.fi

STON.fi là một trong những sàn giao dịch phi tập trung AMM chính trên TON, hỗ trợ tạo pool, thêm và rút thanh khoản với TON và mọi Jetton. Thêm thanh khoản xong bạn nhận LP Token đại diện cho phần vốn của mình trong pool; phí giao dịch phát sinh sẽ thể hiện trong giá trị LP Token.

Hướng dẫn này đi theo thứ tự 「kết nối ví → chọn token → nhập số lượng → xác nhận」, trình bày toàn bộ quy trình thêm thanh khoản và tạo LP Token trên STON.fi.

## Chuẩn bị

1. Ví TON: Tonkeeper ([hướng dẫn cài](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), OpenMask hoặc MyTonWallet.
2. TON trên mainnet để trả Gas, nên có ít nhất 5–10 TON.
3. Cặp token dự định cấp thanh khoản, giá trị hai bên xấp xỉ bằng nhau.
4. Xác nhận địa chỉ hợp đồng và số lượng token; tạo pool cùng Gas thường tốn thêm khoảng 1.7 TON, trong ví cần ít nhất 2.7 TON mới phát được giao dịch.
5. Lưu ý an toàn: tải ví từ kênh chính thức, thử với số tiền nhỏ trước rồi mới thao tác số lớn; lưu cụm từ khôi phục ngoại tuyến.

## Các bước thao tác

### 1. Kết nối ví

Mở trang chính thức của STON.fi: [https://app.ston.fi/pools](https://app.ston.fi/pools), nhấp `Connect Wallet` ở góc phải trên để kết nối ví.

<figure><img src="../.gitbook/assets/en-ton2-ston-pools.png" alt=""><figcaption></figcaption></figure>

Danh sách ví hiện ra để bạn chọn, chọn ví Tonkeeper, sau đó tiện ích ví hiện lên, nhấp kết nối ví.

<figure><img src="../.gitbook/assets/en-ton2-ston-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ton2-ston-tonkeeper.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. Tạo thanh khoản

Nhấp `Add liquidity` trên trang và chọn token bạn muốn thêm vào pool.

<figure><img src="../.gitbook/assets/en-ton3-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

Nhập địa chỉ hợp đồng token và xác định số lượng token muốn thêm.

<figure><img src="../.gitbook/assets/en-ton2-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

### 3. Xác nhận giao dịch

Chắc chắn đúng thì nhấp `Confirm`, cửa sổ ví hiện ra, xác nhận trong ví là xong.

## Kết quả và lưu ý

* Ví xác nhận xong, thấy LP Token tương ứng trên trang pool là thêm thanh khoản thành công.
* Tạo pool cùng Gas thường tốn thêm khoảng 1.7 TON; trong ví cần ít nhất 2.7 TON mới phát được giao dịch.
* Giá trị LP Token thay đổi theo tỷ lệ tài sản trong pool, đây là hiện tượng bình thường của pool AMM, gồm cả yếu tố tổn thất tạm thời; lợi nhuận phí thể hiện ở việc giá trị LP Token tăng lên, STON.fi không hiển thị riêng.
* Nếu không muốn thao tác riêng trên STON.fi, trang TON của GTokenTool cũng có công cụ thanh khoản, phí dịch vụ nền tảng 2 TON/lần, Gas on-chain trả riêng: [Tạo thanh khoản](https://ton.gtokentool.com/fluidity/create) · [Thêm thanh khoản](https://ton.gtokentool.com/fluidity/add) · [Rút thanh khoản](https://ton.gtokentool.com/fluidity/remove) · [Đốt thanh khoản](https://ton.gtokentool.com/fluidity/burn)

## Câu hỏi thường gặp

### Q: Không có ảnh đại diện token trên STON thì làm sao?

**A:** Cần gửi đăng ký với STON và pool phải có thanh khoản trên 10,000 U thì mới vào được danh sách mặc định của STON và có ảnh đại diện. Link đăng ký: [https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### Q: Tạo thanh khoản báo không đủ số dư?

**A:** Tạo pool trên STON, tính cả Gas, tốn thêm khoảng 1.7 TON, trong ví cần ít nhất 2.7 TON mới phát được giao dịch.

### Q: Giao dịch trên STON có phải trả phí không?

**A:** Mỗi giao dịch tốn 0.3% phí, trong đó 0.2% bổ sung vào pool và trả cho nhà cung cấp thanh khoản, 0.1% trả cho giao thức STON.fi.

### Q: Vì sao giá trị LP Token của tôi thay đổi?

**A:** Đây là hiện tượng bình thường của pool AMM, giá trị thay đổi theo tỷ lệ tài sản trong pool, gồm cả yếu tố tổn thất tạm thời.

### Q: Thêm thanh khoản xong sao không thấy lợi nhuận?

**A:** Lợi nhuận thể hiện qua việc giá trị bản thân LP Token tăng lên, STON.fi không hiển thị riêng lợi nhuận phí.

### Q: Lượng thanh khoản thêm tối thiểu là bao nhiêu?

**A:** Về lý thuyết không có giới hạn tối thiểu, nhưng nếu phí Gas chiếm tỷ lệ quá cao thì không kinh tế, nên thêm từ khoảng 10 TON giá trị trở lên.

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
