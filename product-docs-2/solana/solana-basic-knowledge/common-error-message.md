---
description: Các lỗi Program Error thường gặp khi dùng Solana / GTokenTool và hướng xử lý tương ứng.
---

# Tổng hợp lỗi thường gặp on-chain Solana

Lỗi on-chain thường đến từ một lệnh bị thất bại. `Instruction #N Failed` trong ví hoặc trên trang nghĩa là lệnh thứ N gặp lỗi; dưới đây là ý nghĩa của vài nhóm lỗi hay gặp.

## Chuẩn bị

1. Sao chép nguyên văn thông báo lỗi (kèm số Instruction).
2. Mở chữ ký giao dịch trên [Solscan](https://solscan.io) để xem log.
3. Xác nhận mạng là Mainnet và ví còn đủ số dư.

## Lỗi thường gặp

### Account is frozen

**Nghĩa:** tài khoản token bị đóng băng. Khi chưa từ bỏ quyền đóng băng, bên có quyền này có thể đóng băng ATA, khiến không chuyển hay giao dịch được.

**Xử lý:** nếu bạn là bên phát hành, kiểm tra xem có đóng băng nhầm không; nếu tài khoản của bên giao dịch bị đóng băng thì không khớp lệnh được. Phát hành token xong mà cần lên DEX thì thường phải từ bỏ quyền đóng băng.

### Instruction #N Failed - InvalidInput / null

**Nghĩa:** tham số của lệnh thứ N không hợp lệ hoặc đầu vào để trống.

**Xử lý:** kiểm tra địa chỉ token, số lượng, loại pool, trượt giá, thời điểm mở bán... có điền sai không; làm mới trang rồi thử lại; đừng dùng địa chỉ testnet để gửi trên mainnet.

### insufficient funds

**Nghĩa:** không đủ số dư (SOL hoặc một token SPL nào đó).

**Xử lý:** nạp thêm SOL (phí dịch vụ + rent + phí ưu tiên) hoặc bổ sung đủ lượng token tương ứng rồi gửi lại.

### Thứ tự kiểm tra khác

1. Đổi sang RPC chính thức hoặc thử lại sau (lúc mạng tắc dễ bị timeout).
2. Xóa cache của trang (xem [Hướng dẫn xóa cache](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)).
3. Xác nhận chọn đúng loại pool (rút nhầm DEX sẽ báo không có vị thế).
4. Khi hỏi trong nhóm Telegram, gửi kèm **chữ ký giao dịch** và ảnh chụp màn hình.

## Câu hỏi thường gặp

### Q: Số #3, #5 trong lỗi có ý nghĩa cố định không?

**A:** Số chỉ thể hiện thứ tự lệnh, nguyên nhân cụ thể phải xem log của chương trình ứng với lệnh đó, không thể chỉ dựa vào con số mà đoán.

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
