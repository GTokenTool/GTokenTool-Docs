---
---

# Làm sao để Ave kiểm tra toàn xanh?

Ave kiểm tra toàn xanh nghĩa là trên trang kiểm tra bảo mật của Ave không còn cảnh báo rủi ro nào, mọi mục đều được đánh dấu màu xanh, như hình dưới:

<figure><img src="../.gitbook/assets/Snipaste_2026-01-24_14-22-17.png" alt=""><figcaption><p>Minh họa kết quả Ave toàn xanh</p></figcaption></figure>

## Làm sao để đạt kết quả Ave toàn xanh?

### 1. Hợp đồng chuẩn tự động toàn xanh <a href="#id-1-biao-zhun-he-yue-zi-dong-quan-l" id="id-1-biao-zhun-he-yue-zi-dong-quan-l"></a>

Token tạo bằng hợp đồng chuẩn của GTokenTool sẽ tự động toàn xanh khi Ave kiểm tra, tạo tại: [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)

### 2. Hợp đồng chia thưởng làm sao toàn xanh? <a href="#id-2-fen-hong-he-yue-ru-he-quanl" id="id-2-fen-hong-he-yue-ru-he-quanl"></a>

Hợp đồng chia thưởng khi kiểm tra trên Ave có thể hiện cảnh báo về whitelist, blacklist…, không cần lo. Trước tiên xác nhận thuế của hợp đồng không cần sửa nữa, rồi **từ bỏ quyền của hợp đồng**, sau đó vào nhóm Telegram của Ave tìm nhân viên tình nguyện nhờ kiểm tra lại là có thể toàn xanh.

* Nhóm Telegram của Ave: [https://t.me/ave\_community\_zh](https://t.me/ave_community_zh)
* Câu nhắn mẫu: Chào admin, đây là địa chỉ hợp đồng (hợp đồng của bạn) đã từ bỏ quyền, nhờ admin kiểm tra lại giúp, cảm ơn.

Nếu admin không phản hồi thì nghĩa là phải bỏ tiền ra audit. Trong kết quả kiểm tra, Ave gắn cho token nhãn 「đã hoàn thành audit」, mặc định token đã audit đều toàn xanh. Chỉ có điều phải trả phí, khoảng 100U.

<figure><img src="../.gitbook/assets/Snipaste_2026-01-26_16-32-26.png" alt=""><figcaption></figcaption></figure>

### 3. Thuế mua hiển thị 100% thì xử lý thế nào?

Nếu khi tạo hợp đồng bạn bật tính năng 「mở bán thủ công」 thì trước lúc mở bán, thuế mua sẽ là 100% vì người khác không mua được. Sau khi mở bán, dùng địa chỉ không nằm trong whitelist **(địa chỉ không có quyền và không phải địa chỉ marketing)** mua vài lệnh để chứng minh ai cũng mua được. Ave thấy các giao dịch này sẽ tự hạ thuế mua xuống.

### 4. Vì sao thuế bán hiển thị không chính xác? <a href="#id-4-mai-chu-shuilwei-shen-me-bu-zhun-que" id="id-4-mai-chu-shuilwei-shen-me-bu-zhun-que"></a>

Với một số hợp đồng chia thưởng, Ave hiển thị thuế bán cao hơn mức thực tế đã đặt. Nguyên nhân là khi người dùng bán, hợp đồng thực hiện chia thưởng nên kéo thuế lên; Ave dựa trên giao dịch bán thực tế, vì vậy con số hiển thị dao động và thay đổi liên tục. Có ba cách xử lý:

1. Dùng địa chỉ ngoài whitelist bán thêm vài lệnh, Ave sẽ tự hạ thuế bán.
2. Vào nhóm Telegram của Ave nhờ nhân viên tình nguyện xử lý; sau khi kiểm tra lại, họ sẽ hiển thị thuế cố định, không dao động nữa.
3. Khi đăng ký ảnh đại diện trên Ave cũng có thể điền thuế; điền xong là cố định.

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
