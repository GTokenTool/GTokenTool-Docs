---
description: Chế độ 「Xả hàng」trên trang quản lý vốn hóa, cùng tùy chọn đa luồng trong cài đặt nâng cao.
---

# Bán nhanh đa luồng vốn hóa

「Xả hàng」là một chế độ chạy trên trang 「Quản lý vốn hóa」; 「đa luồng」là tùy chọn trong 「Cài đặt nâng cao」của chế độ này. Chúng không phải công cụ riêng. Các bước chọn cặp token, import ví và xem nhật ký xem tại [Bot vốn hóa](jup-volume-bot.md). Cũng có thể vào từ [lối Raydium](raydium-volume-bot.md) rồi chọn 「Xả hàng」.

## Chuẩn bị

1. Một máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Trước tiên chọn token mục tiêu, token cơ sở, DEX và import ví theo bài chính. Xả hàng là thao tác bán, nên ví cần đủ token mục tiêu và SOL để trả phí.
3. Phí giống các chế độ khác của quản lý vốn hóa: mỗi giao dịch từ mỗi ví chịu phí dịch vụ nền tảng 0.001 SOL, giá hội viên 0.0001 SOL; ngoài ra còn phí mạng, phí ưu tiên, phí sàn giao dịch và trượt giá.
4. Trong lúc chạy phải giữ trang hiện tại luôn mở.
5. 「Bán tất cả」trong 「Danh sách ví」là nút khác, dùng để bán token mục tiêu trong các ví đã chọn. Bài này nói về chế độ 「Xả hàng」, không thực hiện 「Bán tất cả」.

## Các bước thao tác

### 1. Vào quản lý vốn hóa, chọn token và ví

Mở [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket), hoặc dùng [lối Raydium](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0). Nhấp **Connect** ở góc phải trên và xác nhận mạng là **Solana Mainnet**. Ảnh trong bài đều là trạng thái trống khi chưa kết nối ví.

Chọn token mục tiêu và token cơ sở trong 「Cặp token」, chọn đúng pool thanh khoản trong 「Chọn DEX」, rồi nhấp 「Import ví」trong 「Danh sách ví」. Các bước đầy đủ xem [Bot vốn hóa](jup-volume-bot.md).

### 2. Chọn 「Xả hàng」và đặt số tiền

Trong 「Chế độ」, chọn 「Xả hàng」. Số tiền mặc định là 「Cố định」1000, ảnh không có hậu tố SOL; cũng đổi được sang 「Tất cả」「Ngẫu nhiên」hoặc 「Phần trăm ngẫu nhiên」. Hãy điền theo lượng bạn muốn bán, đừng coi 1000 là mức bán mặc định dùng được cho mọi token.

Ở đây không có ô 「giá mục tiêu」, cũng không có RaydiumV2, RaydiumV3 hay ô 「loại pool」riêng.

Khoảng cách thực hiện (giây) mặc định 0 đến 1, trượt giá (%) mặc định 10, GAS mặc định chọn 「Mặc định」với giá trị 500000. Cài đặt nâng cao mặc định tắt: đa luồng, nhiều token cùng lúc, số vòng đặt lệnh. Phần mô tả cài đặt nâng cao là: 「Các tính năng tùy chọn đều gom ở đây, mặc định thu gọn; không cần thì đừng động vào.」

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-dump.png" alt="Tham số mặc định của chế độ xả hàng, đa luồng đang tắt"><figcaption><p>Chọn 「Xả hàng」. Số tiền cố định mặc định là 1000, đa luồng mặc định tắt</p></figcaption></figure>

### 3. Khi cần gửi nhiều lệnh cùng lúc, bật 「Đa luồng」

Bật 「Đa luồng」xong, cài đặt nâng cao sẽ hiển thị 「Đã bật 1 mục」. Xuất hiện 「Đa luồng (nhiều giao dịch cùng lúc)」với giá trị mặc định 4; và 「Khoảng cách thực hiện nhiệm vụ (giây)」mặc định 3 đến 4. Phần mô tả trong trang ghi rõ: bật đa luồng thì nhiều worker, mỗi worker tự bốc ví ngẫu nhiên và tự chạy theo khoảng cách ngẫu nhiên.

Không cần gửi nhiều lệnh cùng lúc thì để 「Đa luồng」tắt.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-multithread.png" alt="Bật đa luồng trong chế độ xả hàng, mặc định 4, khoảng cách 3 đến 4 giây"><figcaption><p>Bật 「Đa luồng」xong hiển thị đã bật 1 mục, mặc định 4 lệnh cùng lúc, khoảng cách thực hiện 3 đến 4 giây</p></figcaption></figure>

### 4. Nhấp 「Bắt đầu」và giữ trang mở

Trong 「Nhật ký chạy」, nhấp 「Bắt đầu」, cần kết thúc thì nhấp 「Dừng」. Khi chưa chọn token, 「Giá hiện tại」có thể hiển thị $ NaN. Bên phải hiển thị 「Phí: 0.001 SOL」. Trong lúc chạy hãy giữ trang hiện tại luôn mở. Bài này không có ảnh kết quả chạy.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Nhật ký chạy: bắt đầu, dừng, phí 0.001 SOL"><figcaption><p>Nhấp 「Bắt đầu」. Phí là 0.001 SOL</p></figcaption></figure>

## Kết quả và lưu ý

* 「Xả hàng」và 「Đa luồng」đều nằm trên cùng trang 「Quản lý vốn hóa」, không phải công cụ riêng.
* Chế độ xả hàng hiện tại không có ô 「giá mục tiêu」, cũng không có RaydiumV2, RaydiumV3 hay ô 「loại pool」riêng.
* Mỗi giao dịch từ mỗi ví chịu phí dịch vụ nền tảng 0.001 SOL, giá hội viên 0.0001 SOL; ngoài ra còn phí mạng, phí ưu tiên, phí sàn giao dịch và trượt giá.
* Trong lúc chạy phải giữ trang hiện tại luôn mở. Đóng tab là không còn máy chủ nào đặt lệnh tiếp.
* Mỗi lệnh đều là giao dịch on-chain thật. Trước khi bắt đầu, hãy kiểm tra khối lượng bán, trượt giá và số dư ví.

## Câu hỏi thường gặp

### Q: Số tiền mặc định 1000 của xả hàng có đơn vị gì?

**A:** Trang hiện tại mặc định là 「Cố định」1000, ô nhập này trong ảnh không có hậu tố SOL. Hãy tự điền theo lượng bạn muốn bán, đừng coi 1000 là giá trị mặc định dùng được cho mọi token. Cũng có thể đổi sang 「Tất cả」「Ngẫu nhiên」hoặc 「Phần trăm ngẫu nhiên」.

### Q: Đa luồng mặc định là bao nhiêu?

**A:** Bật 「Đa luồng」xong, 「Đa luồng (nhiều giao dịch cùng lúc)」mặc định là 4, 「Khoảng cách thực hiện nhiệm vụ (giây)」là 3 đến 4. Không cần gửi nhiều lệnh cùng lúc thì để tắt.

### Q: 「Bán tất cả」và 「Xả hàng」có giống nhau không?

**A:** Không. 「Bán tất cả」là nút trong 「Danh sách ví」, dùng để bán token mục tiêu trong các ví đã chọn. 「Xả hàng」là một cách chạy trong 「Chế độ」, có thể đặt số tiền, khoảng cách và bật đa luồng khi cần.

### Q: Phí bao nhiêu? Đóng trang thì sao?

**A:** Mỗi giao dịch từ mỗi ví chịu phí dịch vụ nền tảng 0.001 SOL, giá hội viên 0.0001 SOL, cộng thêm phí mạng, phí ưu tiên, phí sàn và trượt giá. Rời khỏi trang hiện tại là nhiệm vụ dừng lại, không còn máy chủ nào đặt lệnh tiếp.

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
