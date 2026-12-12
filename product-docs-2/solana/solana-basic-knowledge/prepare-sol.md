---
description: Vì sao thao tác trên GTokenTool bắt buộc phải có SOL, và chi phí gồm những phần nào.
---

# Chuẩn bị SOL

## SOL là gì?

SOL là token gốc của Solana, dùng để trả phí giao dịch trên mạng, cũng có thể dùng để stake... **1 SOL = 10⁹ lamports** (0.000000001 SOL = 1 lamport).

## Vì sao cần SOL?

Trên GTokenTool, phát hành token, tạo pool, khóa, chuyển hàng loạt... gần như đều tốn:

* **Phí mạng / phí ưu tiên** (trả cho validator)
* **Rent tài khoản** (tạo ATA, thị trường, tài khoản khóa...; một phần có thể lấy lại khi đóng tài khoản)
* **Phí dịch vụ nền tảng** (mỗi trang công cụ niêm yết một mức khác nhau, ví dụ tạo pool 0.08 SOL, tạo khóa 0.02 SOL...)

Vì vậy trong ví phải chừa đủ SOL, không thể “chỉ có token mà không có SOL”.

## Gợi ý thao tác

1. Rút SOL từ sàn hợp lệ về địa chỉ **Solana** trên Phantom của bạn.
2. Cộng phí dịch vụ niêm yết của công cụ sắp dùng với một ít dự phòng rồi mới chuyển.
3. Trước khi gửi, xem lại dòng phí trên trang và phần ước tính trong ví.

## Câu hỏi thường gặp

### Q: Thất bại thì có bị trừ phí dịch vụ không?

**A:** Phần lớn công cụ không thu phí dịch vụ nền tảng khi giao dịch thất bại, nhưng vẫn có thể mất một ít phí mạng; hãy lấy kết quả on-chain làm chuẩn.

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
