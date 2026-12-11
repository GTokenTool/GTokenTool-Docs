---
description: "Đọc owner() on-chain, chuyển quyền sở hữu hợp đồng cho địa chỉ mới hoặc từ bỏ vĩnh viễn."
---

# Công cụ quyền sở hữu: chuyển / từ bỏ quyền hợp đồng

Công cụ quyền sở hữu đọc `owner()` của hợp đồng, đưa chủ sở hữu hiện tại ra trước mặt rồi quyết định chuyển cho ai hoặc từ bỏ hoàn toàn. Sau khi từ bỏ, các thiết lập như sửa thuế, mint thêm, danh sách đen đều mất hiệu lực với mọi người — kể cả bạn. Cả hai thao tác ghi đều mô phỏng trước khi ký.

## Chuẩn bị

1. Mở công cụ quyền sở hữu: [https://www.gtokentool.com/tool/ownership?chainId=56](https://www.gtokentool.com/tool/ownership?chainId=56), chuyển thanh mạng sang chuỗi chứa token.
2. Chuẩn bị **ví chủ sở hữu hợp đồng**: chuyển và từ bỏ chỉ chủ hiện tại khởi tạo được; ví khác trang sẽ không cho qua.
3. Trước khi chuyển nghĩ địa chỉ chủ mới (phải là ví quản lý lâu dài); trước khi từ bỏ xác nhận ví marketing, chia thưởng đã nhận đúng.

## Các bước thao tác

### 1. Điền địa chỉ token, đọc chủ sở hữu hiện tại

Trong thẻ 「Hợp đồng token」điền địa chỉ token, nhấp `Đọc chủ sở hữu`. Bên dưới hiển thị tên, ký hiệu, độ chính xác tự khai on-chain để xác nhận không chép nhầm; dòng dưới hiển thị `Chủ sở hữu hiện tại: 0x…`. Nếu hợp đồng không có `owner()` trang báo đọc thất bại.

<figure><img src="../../.gitbook/assets/en-tool-own-read.png" alt=""><figcaption><p>Đọc owner(), bên dưới hiển thị thông tin token và chủ sở hữu hiện tại</p></figcaption></figure>

Khi ví hiện tại không phải chủ sở hữu, dưới thẻ báo 「Ví hiện tại 0x… không phải chủ sở hữu hợp đồng (0x…), hãy chuyển sang ví sở hữu rồi thao tác」, hai nút thao tác giữ xám.

### 2. Chuyển quyền sở hữu

Trong thẻ 「Chuyển quyền sở hữu」điền địa chỉ chủ mới, nhấp `Chuyển quyền sở hữu`, xác nhận trong ví. Trạng thái đi từ mô phỏng, chờ ký đến đã xác nhận. Ảnh minh họa kết nối không phải chủ hợp đồng nên nút xám; đổi sang ví chủ mới bấm được.

<figure><img src="../../.gitbook/assets/en-tool-own-transfer.png" alt=""><figcaption><p>Điền địa chỉ chủ mới rồi gửi chuyển</p></figcaption></figure>

### 3. Từ bỏ quyền sở hữu

Thẻ 「Từ bỏ quyền sở hữu」nêu hậu quả trước: xác nhận ví marketing và chia thưởng đã nhận; phí chỉ tự đổi khi tích đến 「ngưỡng thiết lập」, khối lượng giao dịch thấp, thanh khoản nhỏ hoặc đốt quá nhiều có thể lâu không đạt, từ bỏ rồi không hạ ngưỡng được nữa. Chọn `Tôi hiểu từ bỏ quyền sở hữu là không thể hoàn tác`, rồi nhấp nút đỏ `Từ bỏ quyền sở hữu` (cũng chỉ ví chủ bấm được).

<figure><img src="../../.gitbook/assets/en-tool-own-renounce.png" alt=""><figcaption><p>Chọn xác nhận mới gửi được lệnh từ bỏ</p></figcaption></figure>

## Kết quả và lưu ý

* Chuyển thành công thì chủ sở hữu là địa chỉ mới; từ bỏ thành công thì chủ là địa chỉ zero, đọc lại sẽ hiển thị 「(đã từ bỏ quyền sở hữu)」.
* Từ bỏ không thể hoàn tác: không còn chủ sở hữu, các phương thức quản lý sửa thuế, mint thêm, hạn mức, danh sách đen mất hiệu lực với mọi người.
* Chỉ chủ sở hữu gửi được hai giao dịch này; ví khác thấy nhắc và nút xám, đây là bảo vệ của trang không phải lỗi.
* Hai thao tác chỉ tốn Gas on-chain, trang không thu thêm phí dịch vụ.
* Trước khi ghi, trang mô phỏng một lần; mô phỏng thất bại không làm bạn mất Gas.

## Câu hỏi thường gặp

### Q: Từ bỏ quyền sở hữu có đổi ý được không?

**A:** Không. Hợp đồng không còn chủ thì không ai gọi được phương thức quản lý, nên người mua thường coi đây là tín hiệu an toàn.

### Q: Báo 「không phải chủ sở hữu hợp đồng」thì sao?

**A:** Ví đang kết nối không phải owner. Chuyển sang ví đã triển khai hoặc tiếp nhận hợp đồng, đọc lại chủ sở hữu rồi thao tác.

### Q: Đọc chủ sở hữu thất bại vì sao?

**A:** Hợp đồng có thể không có `owner()`, hoặc dùng mô hình quyền khác (multisig, AccessControl, admin proxy). Các hợp đồng này không dùng công cụ để chuyển hoặc từ bỏ được.

### Q: Nên chuyển trước hay từ bỏ trước?

**A:** Còn cần người quản lý thì chuyển; muốn mọi người đều không sửa được thì từ bỏ. Có thể chuyển trước rồi sau từ bỏ, ngược lại thì không.
