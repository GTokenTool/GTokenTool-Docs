---
description: Chỉ cần nhập địa chỉ token là xem được quyền, metadata, mức tập trung nắm giữ và các bể thanh khoản cùng những rủi ro liên quan, không cần kết nối ví.
---

# Phân tích bảo mật hợp đồng Solana

Công cụ phân tích bảo mật hợp đồng đọc quyền của một token Solana, mức tập trung nắm giữ, các bể thanh khoản và thông tin cơ bản, rồi đánh dấu những điểm rủi ro. Công cụ phù hợp cho vòng kiểm tra rủi ro đầu tiên trước khi mua hoặc hợp tác; các kết luận quan trọng vẫn nên xác minh lại trên chuỗi hoặc từ nguồn chính thức của dự án.

Tính năng dùng miễn phí, không cần kết nối ví. Kết quả chỉ mang tính tham khảo, không phải lời khuyên đầu tư.

## Chuẩn bị

1. Địa chỉ hợp đồng token cần phân tích. Hãy lấy từ kênh chính thức của dự án và kiểm tra địa chỉ không bị chép nhầm trước khi xem kết quả.
2. Không cần kết nối ví, cũng không mất phí.

## Các bước thao tác

### 1. Mở trang phân tích bảo mật hợp đồng và chọn đúng mạng

Trong bộ công cụ Solana của GTokenTool, mở 「Phân tích bảo mật hợp đồng」(mục "Rủi ro bảo mật hợp đồng" trong menu quản lý token bên phải). Kiểm tra mạng ở góc phải trên trang là **Solana Mainnet** (mainnet). Tính năng này dùng được cả khi không kết nối ví.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-page.png" alt=""><figcaption><p>Chọn đúng mạng</p></figcaption></figure>

### 2. Nhập địa chỉ token và nhấp "Phân tích"

Dán địa chỉ hợp đồng token cần kiểm tra vào ô "Địa chỉ token", rồi nhấp "Phân tích".

<figure><img src="../../.gitbook/assets/en-soltokb-audit-analyze.png" alt=""><figcaption><p>Nhập token và nhấp phân tích</p></figcaption></figure>

### 3. Xem thông tin cơ bản và phân tích rủi ro

Phân tích xong, trang sẽ hiển thị lần lượt:

**Thông tin cơ bản**: tên token, ký hiệu, địa chỉ hợp đồng, tổng cung, cùng blockchain, độ chính xác, chế độ token (ví dụ SPL Token 2022), địa chỉ người tạo và mô tả. Hãy đối chiếu tên, ký hiệu, tổng cung, độ chính xác và loại chương trình token với thông tin chính thức trước. Chỉ trùng biểu tượng thì chưa chứng minh được là cùng một token.

**Phân tích rủi ro**: góc phải trên tổng hợp số mục "An toàn" và "Có rủi ro", bên dưới là kết quả từng mục, mỗi mục ghi rõ "An toàn" hoặc "Có rủi ro":

* **Hợp đồng công khai**: chương trình token được triển khai trên chuỗi, sau khi phát hành hợp đồng không sửa được nữa.
* **Quyền mint thêm**: khi quyền này còn hiệu lực, người tạo có thể mint thêm token bất cứ lúc nào.
* **Quyền đóng băng**: khi quyền này còn hiệu lực, người tạo có thể đóng băng bất kỳ tài khoản nắm giữ nào.
* **Metadata còn sửa được**: khi metadata còn sửa được, tên, ký hiệu hoặc biểu tượng có thể bị đổi về sau.
* **Tỷ lệ nắm giữ Top 10**: tổng tỷ lệ của 10 địa chỉ nắm giữ nhiều nhất. Tỷ lệ cao nghĩa là độ tập trung lớn, một lệnh bán lớn dễ đè giá.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-risk.png" alt=""><figcaption><p>Thông tin cơ bản và phân tích rủi ro</p></figcaption></figure>

### 4. Xem bể thanh khoản và phân bố nắm giữ

Kéo xuống xem tiếp:

**Bể thanh khoản**: liệt kê các bể thanh khoản của token và số lượng. Không có bể nào thì hiện "Chưa có dữ liệu".

**Phân bố nắm giữ**: hiển thị số địa chỉ nắm giữ, tỷ lệ nắm giữ Top 10, cùng thứ hạng, địa chỉ, tỷ lệ và số lượng của 10 địa chỉ nắm giữ nhiều nhất.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-holders.png" alt=""><figcaption><p>Bể thanh khoản và phân bố nắm giữ</p></figcaption></figure>

## Đọc kết quả thế nào

* Khi ba quyền mint thêm, đóng băng và metadata vẫn còn hiệu lực, người nắm giữ vẫn có thể thay đổi nguồn cung, đóng băng tài khoản hoặc sửa metadata. Trang cũng cảnh báo: token có thể mint thêm hoặc sửa được mức phí là rủi ro cao — ví dụ phí bán bị đổi thành 99% thì thành token "honeypot" chỉ mua được mà không bán được; mint thêm cũng có thể gây ra tình trạng tương tự.
* Tỷ lệ nắm giữ Top 10 càng cao thì lượng token càng tập trung, tác động của ví lớn khi xả hàng lên giá càng lớn.
* Công cụ này chỉ làm vòng kiểm tra đầu tiên, kết quả mang tính tham khảo, không phải lời khuyên đầu tư. Kết luận quan trọng hãy xác minh lại trên trình duyệt khối hoặc nguồn chính thức của dự án.

## Câu hỏi thường gặp

### Q: Dùng phân tích bảo mật hợp đồng có cần kết nối ví không?

**A:** Không. Nhập địa chỉ token là phân tích được.

### Q: Phân tích bảo mật hợp đồng có thu phí không?

**A:** Không thu phí, trang hiển thị phí dịch vụ là "Miễn phí".

### Q: Kết quả báo "An toàn" thì yên tâm mua được chưa?

**A:** Chưa. Kết quả chỉ dùng cho vòng kiểm tra rủi ro đầu tiên, không phải lời khuyên đầu tư; kết luận quan trọng vẫn cần xác minh trên chuỗi hoặc từ nguồn chính thức.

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
