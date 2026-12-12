---
description: Hướng dẫn phụ trợ tạo và rút thanh khoản DLMM / DAMM trên Meteora chính thức hoặc trên GTokenTool.
---

# Thêm / rút pool Meteora swap

Meteora cung cấp hạ tầng thanh khoản trên Solana (gồm pool động, DLMM...). Tạo pool xong, token có cơ hội được các aggregator như Jupiter định tuyến (có hiển thị hay không tùy quy tắc của Jupiter và chất lượng pool).

## Chuẩn bị

1. Ví Solana cùng đủ token mục tiêu và token báo giá (SOL/USDC...).
2. Muốn dễ được aggregator đưa vào danh sách thì cần đáp ứng yêu cầu về quy mô thanh khoản của họ (lấy theo tài liệu Jupiter).
3. Cũng có thể dùng thẳng CreatePool của GTokenTool và chọn **DLMM** hoặc **DAMM V2**.

## Các bước thao tác

### Khuyến nghị: GTokenTool

Mở [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), chọn **DLMM** hoặc **DAMM V2** rồi điền theo hướng dẫn tương ứng. Phí nền tảng **0.08 SOL / pool**.

### Giao diện chính thức (phụ trợ)

1. Mở ứng dụng Meteora: [https://app.meteora.ag](https://app.meteora.ag) (lối vào theo loại pool lấy theo điều hướng trang chính thức). Tìm Create Pool / tạo pool:

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. Chọn Create Pool / tạo pool, rồi chọn loại pool theo dự án (pool biến động / pool ổn định...; một số lựa chọn cho meme có thể khóa thanh khoản vĩnh viễn, hãy đọc kỹ mô tả).

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Chọn Base (token của bạn) và Quote (SOL/USDC...), nhập số lượng ban đầu để xác định giá.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. Xác nhận trong ví xong sẽ vào trang pool, có thể quản lý bằng Deposit / Withdraw / Swap.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### Rút pool

Trên trang pool chính thức chọn **Withdraw**, hoặc dùng [Rút thanh khoản](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) của GTokenTool (với DAMM V2... cần chọn đúng loại pool).

## Câu hỏi thường gặp

### Q: Có bắt buộc đủ 500 USD thanh khoản không?

**A:** Đó là ngưỡng kinh nghiệm trong tài liệu cũ để “dễ lên Jupiter”, không phải điều kiện on-chain bắt buộc khi tạo pool; hãy theo yêu cầu niêm yết/định tuyến mới nhất của Jupiter.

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
