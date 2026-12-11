---
description: Giải thích chế độ 「Volume chống kẹp」trên trang quản lý vốn hóa, gồm dùng token làm phí và flash loan.
---

# Vốn hóa chống kẹp Pump.fun

「Volume chống kẹp」là một chế độ chạy trên trang 「Quản lý vốn hóa」, không phải một địa chỉ riêng. Các bước chọn cặp token, import ví, cài khoảng cách thực hiện và xem nhật ký giống [Bot vốn hóa](jup-volume-bot.md). Bài này chỉ bổ sung những trường riêng của chế độ này.

Có thể vào từ lối Jup [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) hoặc từ [lối Raydium](raydium-volume-bot.md), rồi chọn 「Volume chống kẹp」trong 「Chế độ」.

## Video hướng dẫn

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Chuẩn bị

1. Một máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Trước tiên làm theo [Bot vốn hóa](jup-volume-bot.md) để chọn token mục tiêu, token cơ sở, DEX và import ví.
3. Ví đã import phải tự có SOL để trả phí dịch vụ nền tảng, phí mạng và phí ưu tiên; khi mua còn cần đủ token cơ sở.
4. Phí giống các chế độ khác của quản lý vốn hóa: mỗi giao dịch từ mỗi ví chịu phí dịch vụ nền tảng 0.001 SOL, giá hội viên 0.0001 SOL; ngoài ra còn phí mạng, phí ưu tiên, phí sàn giao dịch và trượt giá.
5. Trong lúc chạy phải giữ trang hiện tại luôn mở.

## Các bước thao tác

### 1. Vào quản lý vốn hóa, chọn token, DEX và ví

Mở [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) (DEX mặc định là PumpFun AMM), hoặc dùng [lối Raydium](raydium-volume-bot.md). Nhấp **Connect** ở góc phải trên và xác nhận mạng là **Solana Mainnet**. Ảnh trong bài đều là trạng thái trống khi chưa kết nối ví.

Chọn token mục tiêu và token cơ sở trong 「Cặp token」, chọn đúng pool thanh khoản trong 「Chọn DEX」, rồi nhấp 「Import ví」trong 「Danh sách ví」. Ảnh và hướng dẫn đầy đủ của các bước này có trong bài chính.

### 2. Chọn 「Volume chống kẹp」và kiểm tra các trường

Trong 「Chế độ」, chọn 「Volume chống kẹp」. Các lựa chọn số tiền giống 「Đẩy giá」, mặc định là 「Cố định」0.01 SOL, cũng chọn được 「Tất cả」「Ngẫu nhiên」「Phần trăm ngẫu nhiên」. Khoảng cách thực hiện (giây) mặc định 0 đến 1, trượt giá (%) mặc định 10, GAS mặc định chọn 「Mặc định」với giá trị 500000.

Trang có gợi ý rằng khi chạy 「Volume chống kẹp」có thể hạ GAS xuống; nếu đã bị kẹp thì có thể nâng GAS lên 2 đến 3 triệu. Hãy điều chỉnh theo tình hình thực tế, đừng chỉ dùng giá trị mặc định.

Cài đặt nâng cao mặc định tắt: đa luồng, nhiều token cùng lúc, dùng token làm phí, flash loan, số vòng đặt lệnh. Trong đó 「Dùng token làm phí」và 「Flash loan」là hai lựa chọn mà volume chống kẹp có thêm so với đẩy giá. Phần mô tả cài đặt nâng cao là: 「Các tính năng tùy chọn đều gom ở đây, mặc định thu gọn; không cần thì đừng động vào.」

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Chế độ volume chống kẹp: số tiền, tham số thực hiện, cùng dùng token làm phí và flash loan"><figcaption><p>Chọn 「Volume chống kẹp」. Trong cài đặt nâng cao thấy 「Dùng token làm phí」và 「Flash loan」, mặc định tắt</p></figcaption></figure>

### 3. Nhấp 「Bắt đầu」và giữ trang mở

Trong 「Nhật ký chạy」, nhấp 「Bắt đầu」, cần kết thúc thì nhấp 「Dừng」. Khi chưa chọn token, 「Giá hiện tại」có thể hiển thị $ NaN. Bên phải hiển thị 「Phí: 0.001 SOL」. Trong lúc chạy hãy giữ trang hiện tại luôn mở. Bài này không có ảnh kết quả chạy.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Nhật ký chạy: bắt đầu, dừng, phí 0.001 SOL"><figcaption><p>Nhấp 「Bắt đầu」. Phí là 0.001 SOL</p></figcaption></figure>

## Kết quả và lưu ý

* 「Volume chống kẹp」là một chế độ trên cùng trang, không phải công cụ riêng và cũng không có địa chỉ riêng.
* Đừng để trượt giá khi mua quá cao và cũng đừng mua quá nhanh. Dù đã dùng 「Dùng token làm phí」hay 「Flash loan」, rủi ro thực tế vẫn phụ thuộc vào trượt giá và số tiền mỗi lệnh.
* Mỗi giao dịch từ mỗi ví chịu phí dịch vụ nền tảng 0.001 SOL, giá hội viên 0.0001 SOL; ngoài ra còn phí mạng, phí ưu tiên, phí sàn giao dịch và trượt giá.
* Trong lúc chạy phải giữ trang hiện tại luôn mở. Mỗi lệnh đều là giao dịch on-chain thật.
* Biểu mẫu và phần trợ giúp hiện tại không có nội dung về Token2022, Ultra, GMGN, RPC hay trượt giá thông minh. Bài này cũng không dùng lại câu kết kiểu 「chủ yếu giao dịch trong nội bộ PUMP」vốn không còn trên trang hiện tại.

## Câu hỏi thường gặp

### Q: 「Volume chống kẹp」khác gì 「Bơm khối lượng giao dịch」?

**A:** 「Bơm khối lượng giao dịch」đặt lệnh theo xác suất mua, xác suất bán, khoảng tiền mua, phần trăm tiền bán và 「Ngưỡng tối thiểu token bán ()」. 「Volume chống kẹp」có các lựa chọn số tiền giống 「Đẩy giá」và có thêm 「Dùng token làm phí」cùng 「Flash loan」. Cả hai chế độ đều nằm trên cùng trang 「Quản lý vốn hóa」.

### Q: Có bắt buộc vào từ lối Jup mới dùng được volume chống kẹp?

**A:** Không. Lối Raydium cũng chọn được 「Volume chống kẹp」. Phần mô tả trong trang từng ghi chế độ này chỉ có ở lối vào của aggregator, nhưng trên trang hiện tại cả hai lối đều thấy chế độ này.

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
