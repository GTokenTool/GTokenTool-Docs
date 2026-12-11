---
description: "Phát hành token là gì, chọn chuỗi nào, có cần code không — những khái niệm cần nắm rõ trước lần phát hành đầu tiên"
---

# Nhận thức cơ bản

Phát hành token là gì, chọn chuỗi nào, có cần code không — những khái niệm cần nắm rõ trước lần phát hành đầu tiên. Thao tác chi tiết xem hướng dẫn từng tính năng.

## Hướng dẫn liên quan

- [Tổng quan tính năng](../functions.md)
- [Hỗ trợ đa chuỗi](../evm/start/duo-lian-zhi-chi.md)
- [So sánh các loại token](../chuang-jian-dai-bi/dai-bi-lei-xing.md)

Mục này tập trung vào khái niệm cốt lõi và logic nền tảng của việc phát hành token, giúp người mới hình thành nhận thức đúng và tránh vấp vì nhầm lẫn khái niệm. Các câu hỏi chính gồm:

### 1. 「Phát hành token」mà chúng ta hay nói cụ thể là gì?

* **Phát hành token:** là tạo một Token trên một blockchain, tên và số lượng của token hoàn toàn do bạn quyết định; bạn chính là người sáng lập của đồng coin đó.

### 2. Người mới nên phát hành trên chuỗi nào?

* **Phù hợp kỹ thuật với người mới:** xét về ngưỡng kỹ thuật và chi phí, **Binance Smart Chain (BSC) và Solana** phù hợp hơn để người mới thử sức; GTokenTool hỗ trợ nhiều chuỗi chính.

### 3. Làm thế nào để phát hành token?

* Thông thường, phát hành token cần lập trình viên viết code rồi triển khai code lên blockchain. Nếu bạn không biết viết code, có thể dùng nền tảng phát hành một cú nhấp như GTokenTool. Chỉ cần trả một khoản phí dịch vụ nhỏ là tạo được token.

### 4. Nền tảng phát hành có backdoor không?

* Nền tảng phát hành kiếm phí dịch vụ, tức phí tạo token. Mỗi lần tạo token GTokenTool đều thu phí tương ứng. Hợp đồng của GTokenTool là mã nguồn mở, có thể xác minh trên trình duyệt khối. Nếu lo ngại, bạn có thể tự audit mã hợp đồng.

### 5. Phát hành token phải trả bao nhiêu phí dịch vụ?

* Phí phát hành khác nhau theo từng blockchain, thường thanh toán bằng coin gốc của chuỗi đó. Ví dụ, phát hành trên BSC thì thu BNB; phát hành trên Solana thì thu SOL làm phí dịch vụ. Phí cụ thể từng chuỗi xem tại [tài liệu phí](https://docs.gtokentool.com/fu-wu-fei-yong).

### 6. Phát hành xong có giao dịch được không?

* Chỉ cần tạo bể thanh khoản (Liquidity Pool) cho token là có thể giao dịch.

### 7. Token phát hành có lên được Binance, OKX không?

* Về lý thuyết là không, cần có sự hỗ trợ của sàn mới được.

### 8. Token phát hành có hiển thị giá không?

* Một số nền tảng có hỗ trợ hiển thị (như Ave, GMGN, Dextool), một số không; cụ thể cần hỏi bộ phận hỗ trợ của nền tảng tương ứng.

### 9. Token phát hành có hiển thị ảnh đại diện, mô tả không?

* Quy tắc của từng nền tảng, ví khác nhau — có nơi hiển thị trực tiếp, có nơi phải trả phí mới hiển thị, có nơi không hỗ trợ.

### 10. Token tôi tạo có lên được GMGN, Eagle không?

* Tất nhiên được, chỉ cần tạo thanh khoản và có giao dịch, GMGN, Ave, Dextool, DexScreener (Eagle)… đều tra được token.

### 11. Token tôi phát hành có được kiểm tra rủi ro toàn xanh không? Có rủi ro cao không?

* Rủi ro khác nhau theo blockchain và tính năng của token. Nếu bạn đặc biệt quan tâm rủi ro, đừng tạo token có tính năng; hãy tạo token chuẩn, kiểm tra rủi ro sẽ toàn xanh. Vì hễ có tính năng là có thể có rủi ro.

### 12. Sàn nội bộ là gì? Khác gì với phát hành một cú nhấp?

<table><thead><tr><th width="101.99996948242188">Loại</th><th>Yêu cầu bể thanh khoản</th><th>Quyền sở hữu token</th><th>Cơ chế tính năng</th><th>Quyền kiểm soát của dự án</th></tr></thead><tbody><tr><td>Phát hành sàn nội bộ</td><td>Không cần tạo bể thanh khoản</td><td>Phải mua, không có token ban đầu</td><td>Không có tính năng</td><td>Gần như không có quyền kiểm soát</td></tr><tr><td>Phát hành một cú nhấp</td><td>Cần tự tạo bể thanh khoản</td><td>Toàn bộ vào ví của bạn</td><td>Có thể tạo nhiều tính năng</td><td>Quyền kiểm soát lớn hơn</td></tr></tbody></table>

* Phát hành sàn nội bộ: sau khi phát hành không cần tạo bể thanh khoản, nhưng bạn không có token trong tay mà phải mua. Ngoài ra token sàn nội bộ không có cơ chế tính năng, dự án gần như không có quyền kiểm soát.
* Phát hành một cú nhấp: sau khi phát hành, toàn bộ token vào địa chỉ của bạn nhưng phải tự tạo bể thanh khoản. Dự án có quyền kiểm soát lớn hơn, có thể tạo token với nhiều tính năng khác nhau.

Hiện GTokenTool ngoài [phát hành một cú nhấp](https://sol.gtokentool.com/zh-CN/Token/createToken) còn hỗ trợ [phát hành sàn nội bộ Pump](https://sol.gtokentool.com/zh-CN/pump/bundle) và [phát hành LetsBonk](https://sol.gtokentool.com/zh-CN/LetsBonk/createToken), kèm nhiều công cụ giao dịch theo bó giúp giao dịch hiệu quả hơn.

### 13. Quyền của token nằm trong tay ai? Muốn sửa tính năng thì làm sao?

* Một số token có quyền, một số không (ví dụ token chuẩn). Giả sử token bạn tạo có quyền, quyền này mặc định thuộc địa chỉ ví đã trả phí phát hành. Qua bảng điều khiển hoặc công cụ quản lý quyền của chúng tôi, bạn có thể dùng các quyền này hoặc từ bỏ quyền.
* [Quản lý token Solana](https://sol.gtokentool.com/), [bảng điều khiển token đa chuỗi BSC](https://www.gtokentool.com/managetokens).

<figure><img src="../.gitbook/assets/Snipaste_2026-12-01_14-17-34.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2026-12-01_14-20-46.png" alt=""><figcaption></figcaption></figure>

### 14. Phát hành token cần chuẩn bị ví gì?

* **Ví (phần mềm/tiện ích):** nếu dùng máy tính, cần cài Chrome và tiện ích ví; chúng tôi khuyên dùng tiện ích MetaMask và OKX Web3. Nếu dùng điện thoại, khuyên dùng ví OKX, ví TP, ví MetaMask…
* **Tài sản (token):** phần mềm ví sẽ tạo địa chỉ ví, trong địa chỉ cần có tài sản liên quan để trả phí phát hành. Ví dụ phát hành trên BSC thì ví cần có ít nhất 0.05 BNB.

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
