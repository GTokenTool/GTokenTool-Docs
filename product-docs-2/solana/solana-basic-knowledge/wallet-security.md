---
description: Thực hành bảo mật ví và private key khi dùng GTokenTool.
---

# Bảo mật ví

## Các điểm an toàn

1. **Private key chỉ ở máy bạn**: nếu GTokenTool có tính năng tạo hoặc ký cục bộ, khóa chỉ nên được dùng trên thiết bị của bạn; đừng gửi cụm từ khôi phục cho bất kỳ 「nhân viên hỗ trợ」nào.
2. **Tách riêng khoản lớn**: với công cụ hàng loạt cần dán private key, hãy dùng **ví nhỏ, chỉ để thao tác**, đừng dùng ví đang giữ tài sản chính.
3. **Chống nhìn trộm khi sao chép**: khi sao chép private key, cẩn thận bị chiếm clipboard; nên đối chiếu theo từng đoạn và xóa clipboard sau khi dùng.
4. **Nền tảng chính thức không đòi private key**: ai đòi cụm từ khôi phục trên Telegram / Twitter đều là lừa đảo.
5. **Kiểm tra tên miền**: chỉ dùng `sol.gtokentool.com` và các liên kết có trong tài liệu.
6. **Lộ là chuyển ngay**: khi xác nhận private key đã lộ, lập tức chuyển tài sản sang ví mới và ngừng dùng ví cũ để ký.

## Câu hỏi thường gặp

### Q: Kết nối ví có phải là chuyển coin cho nền tảng không?

**A:** Kết nối chỉ là cấp quyền cho trang yêu cầu ký; mỗi lần chuyển/cấp quyền vẫn cần bạn xác nhận trong ví. Hãy đọc kỹ lệnh cụ thể trong cửa sổ ví.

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
