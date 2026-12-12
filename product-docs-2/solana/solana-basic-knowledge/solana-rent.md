---
description: Rent tài khoản trên Solana là gì, vì sao lấy lại được, và liên hệ với ATA cùng phí dịch vụ công cụ.
---

# Rent Solana

Solana dùng tài khoản để lưu dữ liệu. Chiếm chỗ lưu trữ thì phải ký quỹ **rent**, tính bằng SOL; mức rent phụ thuộc kích thước dữ liệu của tài khoản.

## Các điểm chính

* Lần đầu nhận một mint mới, hệ thống thường tự tạo **ATA (tài khoản token liên kết)** và khóa khoảng **0.00204 SOL** rent (con số cụ thể tùy mạng và loại tài khoản).
* Phần lớn trường hợp, **đóng tài khoản là rent được hoàn lại** cho chủ tài khoản.
* Các công cụ như [thu hồi rent](../wallet-management/rent-withdrawal.md) của GTokenTool chính là quét và đóng các tài khoản token không còn dùng để lấy lại rent (phí dịch vụ nền tảng tính riêng).

## Khác gì phí dịch vụ nền tảng

* **Rent**: ký quỹ lưu trữ on-chain, có thể lấy lại (sau khi đóng tài khoản).
* **Phí dịch vụ nền tảng**: giá dịch vụ của công cụ, thu theo hiển thị trên từng trang.
* **Phí mạng**: phí trả cho mạng ở mỗi giao dịch.

## Câu hỏi thường gặp

### Q: Sao tạo pool, tạo thị trường lại cần nhiều SOL ngay?

**A:** Ngoài phí nền tảng, còn phải tạo nhiều tài khoản chương trình và trả rent (ví dụ hàng đợi OpenBook, tài khoản pool). Đây không phải “thợ đào tự nâng giá”mà là chi phí tạo tài khoản.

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
