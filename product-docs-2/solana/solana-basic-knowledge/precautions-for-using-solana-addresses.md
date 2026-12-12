---
description: Địa chỉ Solana gần như không có checksum, phải đối chiếu đầy đủ trước khi chuyển để tránh rơi vào “địa chỉ hố đen”.
---

# Lưu ý khi dùng địa chỉ Solana

Địa chỉ ví Solana được mã hóa Base58, thường dài 43 hoặc 44 ký tự, cả hai độ dài đều có thể là địa chỉ hợp lệ.

Khác với một số chuỗi có checksum mạnh: địa chỉ Solana **rất khó phát hiện “sao thiếu một ký tự”chỉ bằng hình thức** — chuỗi sau khi sửa thường vẫn “trông hợp lệ”nhưng không liên quan tới private key gốc, tài sản chuyển vào thường **không lấy lại được** (tương đương hố đen).

## Gợi ý thao tác

1. Trước khi chuyển, đối chiếu 4–6 ký tự đầu và cuối, hoặc dùng sổ địa chỉ của ví.
2. Chuyển thử số nhỏ trước, rồi mới chuyển số lớn.
3. Khi rút từ sàn, chọn kỹ mạng **Solana** và địa chỉ.
4. Đừng tự thêm bớt ký tự để “sửa”độ dài địa chỉ.

## Câu hỏi thường gặp

### Q: 43 hay 44 ký tự mới đúng?

**A:** Cả hai đều có thể đúng, tùy kết quả mã hóa của từng địa chỉ; hãy lấy địa chỉ đầy đủ ví hiển thị làm chuẩn, đừng tự thêm hay bớt ký tự.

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
