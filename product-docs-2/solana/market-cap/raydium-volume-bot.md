---
description: Vào cùng một bộ công cụ quản lý vốn hóa từ lối Raydium, DEX mặc định là Raydium AMM.
---

# Bot vốn hóa Raydium

Lối vào Raydium mở đúng bộ công cụ 「Quản lý vốn hóa」, chỉ khác là thanh điều hướng bên trái là Raydium, cột bên phải ghi 「Mô-đun này · Khu Raydium」, DEX mặc định là Raydium AMM. Tiêu đề trang vẫn là 「Quản lý vốn hóa」, bốn chế độ, danh sách ví và nhật ký chạy giống hệt lối Jup. Chi tiết đầy đủ về cặp token, chế độ và phí xem tại [Bot vốn hóa](jup-volume-bot.md).

## Video hướng dẫn

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## Chuẩn bị

1. Một máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Địa chỉ token mục tiêu và ví sẽ thực hiện giao dịch.
3. Ví đã import phải tự có SOL để trả phí dịch vụ nền tảng, phí mạng và phí ưu tiên; khi mua còn cần đủ token cơ sở.
4. Phí giống lối Jup: mỗi giao dịch từ mỗi ví chịu phí dịch vụ nền tảng 0.001 SOL, giá hội viên 0.0001 SOL; ngoài ra còn phí mạng, phí ưu tiên, phí sàn giao dịch và trượt giá.
5. Trong lúc chạy phải giữ trang hiện tại luôn mở.

## Các bước thao tác

### 1. Vào quản lý vốn hóa từ lối Raydium

Mở lối Raydium: [https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)

Xác nhận thanh điều hướng bên trái là Raydium, cột bên phải ghi 「Mô-đun này · Khu Raydium」, 「Chọn DEX」mặc định là Raydium AMM. Nhấp **Connect** ở góc phải trên, xác nhận mạng là **Solana Mainnet** và ngôn ngữ là tiếng Trung. Ảnh trong bài đều là trạng thái trống khi chưa kết nối ví.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-enter.png" alt="Vào quản lý vốn hóa từ lối Raydium, DEX mặc định là Raydium AMM"><figcaption><p>Tiêu đề trang ở lối Raydium vẫn là quản lý vốn hóa, DEX mặc định là Raydium AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-token-pair.png" alt="Cặp token, Chọn DEX mặc định là Raydium AMM"><figcaption><p>Khu cặp token giống lối Jup, chỉ khác DEX mặc định là Raydium AMM</p></figcaption></figure>

Trên trang không có RaydiumV2, RaydiumV3 hay ô 「loại pool」riêng. Muốn đổi pool trong họ Raydium, hãy chọn Raydium AMM, Raydium CPMM hoặc Raydium CLMM ở 「Chọn DEX」. Danh sách đủ 11 mục, cùng chuyện mô tả trong trang nói 「Raydium Auto」nhưng menu thả xuống không có, xem tại [Bot vốn hóa](jup-volume-bot.md).

### 2. Chọn cặp token, import ví và cài chế độ

Giống bài chính: chọn token mục tiêu và token cơ sở trong 「Cặp token」, nhấp 「Import ví」trong 「Danh sách ví」, rồi chọn đẩy giá, xả hàng, bơm khối lượng giao dịch hoặc volume chống kẹp. Nhắc nhở 「Những điều cần biết khi dùng」cũng áp dụng: trượt giá đừng để quá cao, mua đừng quá nhanh; nếu có nhiều pool thanh khoản, hãy chọn đúng DEX tương ứng.

### 3. Nhấp 「Bắt đầu」và giữ trang mở

Các nút trong 「Nhật ký chạy」cũng là 「Bắt đầu」「Dừng」「Xóa nhật ký」「Tra pool thanh khoản」, bên phải hiển thị 「Phí: 0.001 SOL」. Sau khi nhấp 「Bắt đầu」, hãy giữ trang hiện tại luôn mở; cần kết thúc thì nhấp 「Dừng」. Bài này không có ảnh kết quả chạy, cũng không nhấp 「Tra pool thanh khoản」hay 「Bán tất cả」.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Nhật ký chạy: bắt đầu, dừng, phí 0.001 SOL"><figcaption><p>Nhật ký chạy ở lối Raydium giống lối Jup, phí là 0.001 SOL</p></figcaption></figure>

## Kết quả và lưu ý

* Đây là lối Raydium của cùng bộ công cụ 「Quản lý vốn hóa」, không phải một sản phẩm khác. DEX mặc định là Raydium AMM, không phải PumpFun AMM.
* Trên trang không có RaydiumV2, RaydiumV3 hay ô 「loại pool」riêng.
* Mỗi giao dịch từ mỗi ví chịu phí dịch vụ nền tảng 0.001 SOL, giá hội viên 0.0001 SOL; ngoài ra còn phí mạng, phí ưu tiên, phí sàn giao dịch và trượt giá.
* Trong lúc chạy phải giữ trang hiện tại luôn mở. Mỗi lệnh đều là giao dịch on-chain thật.

## Câu hỏi thường gặp

### Q: Địa chỉ cũ marketManagement giờ dẫn tới đâu?

**A:** `https://sol.gtokentool.com/zh-CN/market/marketManagement` sẽ chuyển hướng sang lối Jup `https://sol.gtokentool.com/zh-CN/market/jupMarket`. Muốn vào từ lối Raydium với Raydium AMM được chọn sẵn, hãy dùng `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0`.

### Q: Còn chọn được Raydium V2 hay V3 không?

**A:** Trang hiện tại không có RaydiumV2, RaydiumV3 hay ô 「loại pool」riêng. Hãy chọn thẳng Raydium AMM, Raydium CPMM hoặc Raydium CLMM trong 「Chọn DEX」.

### Q: Phí và chế độ có giống bài Jup không?

**A:** Giống. Bốn chế độ, danh sách ví, nhật ký chạy và phí đều nằm trên cùng một trang. Các bước đầy đủ xem tại [Bot vốn hóa](jup-volume-bot.md).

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
