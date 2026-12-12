---
description: Chọn Bonk trong mục chọn DEX của trang quản lý vốn hóa. Trang hiện tại không có giao diện Letsbonk riêng.
hidden: true
---

# Vốn hóa Jup cho token Letsbonk

Nếu token bạn muốn giao dịch nằm trên sàn Bonk, bạn vẫn dùng chính trang “Quản lý vốn hóa”đó, chỉ cần chọn “Bonk”trong “Chọn DEX”. Menu thả xuống hiện tại không có tên Letsbonk hay LetsBonk, cũng không có giao diện Letsbonk riêng.

Các bước đầy đủ (chọn cặp token, import ví, bốn chế độ, phí và nhật ký chạy) xem tại [Bot vốn hóa](jup-volume-bot.md). Bài này chỉ nói cách chọn tới Bonk.

## Video hướng dẫn

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Chuẩn bị

1. Một máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Địa chỉ token mục tiêu và ví sẽ thực hiện giao dịch. Hãy chắc chắn pool thanh khoản của token nằm trên Bonk.
3. Phí giống các lựa chọn khác của quản lý vốn hóa: mỗi giao dịch từ mỗi ví chịu phí dịch vụ nền tảng 0.001 SOL, giá hội viên 0.0001 SOL; ngoài ra còn phí mạng, phí ưu tiên, phí sàn giao dịch và trượt giá.
4. Trong lúc chạy phải giữ trang hiện tại luôn mở.

## Các bước thao tác

### 1. Vào trang quản lý vốn hóa

Mở [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket). Thanh điều hướng bên trái là “Vốn hóa”, DEX mặc định là PumpFun AMM. Cũng có thể vào từ [lối Raydium](raydium-volume-bot.md). Nhấp **Connect** ở góc phải trên và xác nhận mạng là **Solana Mainnet**. Ảnh trong bài đều là trạng thái trống khi chưa kết nối ví.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Trang quản lý vốn hóa, DEX mặc định là PumpFun AMM"><figcaption><p>Vào trang quản lý vốn hóa. Đây không phải giao diện Letsbonk riêng</p></figcaption></figure>

### 2. Chọn “Bonk”trong “Chọn DEX”

Trong “Cặp token”, mở “Chọn DEX”. Menu thả xuống có 11 mục, trong đó có “Bonk”, không có Letsbonk hay LetsBonk. Danh sách đầy đủ: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe.

Chọn “Bonk”xong, chọn tiếp token mục tiêu và token cơ sở, nhấp “Import ví”trong “Danh sách ví”rồi cài đẩy giá, xả hàng, bơm khối lượng giao dịch hoặc volume chống kẹp. Các bước này giống bài chính nên không lặp lại ở đây.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Menu Chọn DEX có Bonk"><figcaption><p>Chọn “Bonk”trong Chọn DEX. Menu không có tên Letsbonk</p></figcaption></figure>

### 3. Bắt đầu theo các bước thường lệ của quản lý vốn hóa

Kiểm tra tham số rồi nhấp “Bắt đầu”trong “Nhật ký chạy”và giữ trang hiện tại luôn mở. Ví dụ đẩy giá xem [Bot vốn hóa](jup-volume-bot.md), volume chống kẹp xem [Vốn hóa chống kẹp Pump.fun](pump.fun-market-cap-anti-pinch-brush-amount.md), xả hàng và đa luồng xem [Bán nhanh đa luồng vốn hóa](market-cap-multi-threaded-rapid-market-dumping.md).

## Kết quả và lưu ý

* Bonk chỉ là một lựa chọn trong “Chọn DEX”trên cùng trang, không phải sản phẩm Letsbonk riêng hay một giao diện khác.
* Mỗi giao dịch từ mỗi ví chịu phí dịch vụ nền tảng 0.001 SOL, giá hội viên 0.0001 SOL; ngoài ra còn phí mạng, phí ưu tiên, phí sàn giao dịch và trượt giá.
* Nếu token có nhiều pool thanh khoản, hãy chọn đúng DEX tương ứng. Chọn sai sàn có thể khiến giao dịch thất bại hoặc phát sinh thiệt hại.
* Trong lúc chạy phải giữ trang hiện tại luôn mở. Mỗi lệnh đều là giao dịch on-chain thật.

## Câu hỏi thường gặp

### Q: Trang hiện tại còn DEX nào tên Letsbonk không?

**A:** Tên trong menu “Chọn DEX”là “Bonk”, không có Letsbonk hay LetsBonk. Hãy chọn theo nhãn trong menu.

### Q: Chọn Bonk xong thì chế độ và phí có khác không?

**A:** Không có bộ tham số riêng. Bốn chế độ, danh sách ví, nhật ký chạy và phí đều giống các lựa chọn DEX khác, xem [Bot vốn hóa](jup-volume-bot.md).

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
