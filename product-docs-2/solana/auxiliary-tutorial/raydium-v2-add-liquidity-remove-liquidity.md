---
description: Hướng dẫn tạo và rút thanh khoản trên giao diện chính thức Raydium bản cũ (V2 / AMM); nên ưu tiên CreatePool của GTokenTool.
---

# Tạo / rút thanh khoản Raydium V2

Bài này mô tả quy trình chung để thêm và rút pool trên **giao diện thanh khoản bản cũ của Raydium** (thường gọi là V2 / AMM chuẩn, phụ thuộc thị trường OpenBook). Nếu bạn chủ yếu dùng GTokenTool, nên đi thẳng qua trang tạo pool của nền tảng; phí và các bước lấy theo trang hiện tại.

## Chuẩn bị

1. Ví Solana như Phantom, để ở mạng mainnet.
2. Token mục tiêu thường phải đã **từ bỏ quyền đóng băng** (nếu không, tạo pool trên giao diện chính thức có thể báo `freeze authority enabled`). Có thể thao tác ở [Quản lý token](https://sol.gtokentool.com/zh-CN/Token/management).
3. Nếu đi theo đường V2 bản cũ của Raydium, thường cần có **OpenBook Market ID** trước. Trên GTokenTool, hãy ưu tiên dùng [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) và chọn **AMM V4** (quy trình tự tạo thị trường, không cần giữ riêng trang hướng dẫn “tạo / tra market ID”nữa).
4. Chừa sẵn phí tạo pool chính thức, rent thị trường và phí mạng (con số thay đổi theo cấu hình Raydium/OpenBook, lấy theo hiển thị trên từng trang).

## Các bước thao tác

### Cách khuyến nghị: tạo pool một chỗ với GTokenTool

Mở [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), chọn **AMM V4** (hoặc CPMM...) và làm theo hướng dẫn tương ứng trong [Quản lý thanh khoản](../liquidity-management/). Phí dịch vụ nền tảng là **0.08 SOL / pool**.

### Thêm pool trên giao diện V2 chính thức (phụ trợ)

1. Có Market ID rồi thì mở trang thanh khoản của Raydium (tên miền và lối vào chính thức có thể thay đổi, hãy theo điều hướng hiện tại của [raydium.io](https://raydium.io); tài liệu cũ thường ghi `v2.raydium.io/pools`). Nếu chưa kịp lưu Market ID, có thể tìm mã giao dịch tạo thị trường trên trình duyệt khối Solana rồi xem trong chi tiết giao dịch:

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. Kết nối ví → tạo pool → điền OpenBook market ID.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Đặt số lượng hai bên và thời điểm mở bán → xác nhận khởi tạo. Thường phải phê duyệt **nhiều** giao dịch trong ví; bỏ sót một lệnh là thất bại.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. Lưu lại AMM / pool ID. Trước giờ mở bán, giao diện có thể chưa hiển thị vị thế.

### Rút thanh khoản trên giao diện chính thức

1. Vào “Thanh khoản / Portfolio”của Raydium, tìm vị thế của bạn.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. Chọn rút, nhập số lượng hoặc tỷ lệ LP (MAX là toàn bộ) → xác nhận trong ví.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

Cũng có thể dùng [Rút thanh khoản](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) của GTokenTool (phí dịch vụ **0.005 SOL**).

## Kết quả và lưu ý

* Giao diện chính thức thỉnh thoảng bị lag là chuyện thường; treo lâu không phản hồi thì làm mới trang, đổi node hoặc chuyển sang GTokenTool.
* Trên Solana, cách “khóa pool”phổ biến là [đốt LP](../liquidity-management/burn-liquidity.md) hoặc [tạo khóa](../lock/create-lock.md), chứ không phải kiểu nền tảng khóa tập trung.

## Câu hỏi thường gặp

### Q: Báo base token freeze authority enabled?

**A:** Từ bỏ quyền đóng băng trước rồi mới tạo pool.

### Q: Báo base lot size is zero?

**A:** Số dư bên báo giá không đủ hoặc số lượng quá thấp, hãy tăng lượng token báo giá.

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
