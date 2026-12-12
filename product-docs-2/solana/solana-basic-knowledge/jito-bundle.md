---
description: Jito Bundle (bó giao dịch) giúp nhiều giao dịch thực thi nguyên tử thế nào, và cách dùng trong GTokenTool.
---

# Jito bundle

## Jito Bundle là gì?

Jito Bundle gom nhiều giao dịch lại, cố gắng thực thi theo thứ tự và **nguyên tử**: các giao dịch trong bó hoặc cùng lên chuỗi theo thiết kế, hoặc tránh được tình huống “chỉ thành công một nửa”khi thất bại (kết quả cụ thể tùy bên bảo lãnh/xây dựng block).

Ví dụ dễ hiểu: nếu “tạo thanh khoản + mua”được gói thành một bó, sẽ giảm rủi ro bị sandwich hoặc bị chen ngang khi hai lệnh lên chuỗi riêng rẽ.

## Liên hệ với GTokenTool

1. **Tiền boa cho validator/builder**: nâng mức ưu tiên đóng gói.
2. **Chiến lược nhiều bước**: ở các công cụ tạo pool, mua, chuyển trung gian sau khi phát hành token, nếu trang có tùy chọn Jito thì bật theo hướng dẫn.
3. **Không phải vạn năng**: sai tham số, không đủ số dư, quyền tài khoản không đúng thì bó vẫn thất bại; khi thất bại thường không thu phí dịch vụ thành công của nền tảng, nhưng vẫn có thể mất chi phí mạng.

## Câu hỏi thường gặp

### Q: Mọi thao tác trên GTokenTool đều đi qua Jito à?

**A:** Không. Chỉ một số công cụ/chế độ có; hãy xem trang có hiện tiền boa bó hay công tắc liên quan Jito hay không.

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
