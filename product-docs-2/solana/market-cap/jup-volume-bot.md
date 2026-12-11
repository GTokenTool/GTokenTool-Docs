---
description: Chọn cặp token và DEX trên trang quản lý vốn hóa, import ví rồi chạy hàng loạt theo đẩy giá, xả hàng, bơm khối lượng giao dịch hoặc volume chống kẹp.
---

# Bot vốn hóa

Quản lý vốn hóa cho phép đặt sẵn và tự động thực hiện các lệnh giao dịch, đặt hàng loạt trên DEX đã chọn. Bài hướng dẫn volume chống kẹp, xả hàng đa luồng trong tài liệu, cùng lối vào Raydium, đều mở chung một trang 「Quản lý vốn hóa」, chỉ khác DEX mặc định hoặc chế độ được giải thích.

Bài này đi từ lối 「Vốn hóa」, DEX mặc định khi mở là PumpFun AMM, và lấy 「Đẩy giá」làm ví dụ đầy đủ. Phần volume chống kẹp, xả hàng đa luồng và lối Raydium xem ở liên kết cuối bài.

## Video hướng dẫn

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Chuẩn bị

1. Một máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Địa chỉ token mục tiêu. Token cơ sở (token giá trị) mặc định là SOL khi mở trang.
3. Ví sẽ thực hiện giao dịch. Thêm bằng nút 「Import ví」trong 「Danh sách ví」. Tuyệt đối không gửi private key cho bất kỳ ai, cũng không để lộ private key trong chat hay ảnh chụp màn hình.
4. Ví đã import phải tự có SOL để trả phí dịch vụ nền tảng, phí mạng và phí ưu tiên; khi mua còn cần đủ token cơ sở.
5. Phí: quản lý vốn hóa thu phí dịch vụ nền tảng 0.001 SOL cho mỗi giao dịch từ mỗi ví, giá hội viên 0.0001 SOL; mỗi giao dịch vẫn phải trả phí mạng Solana, phí ưu tiên, phí sàn giao dịch và trượt giá. Ví kết nối dùng để xác thực tư cách hội viên và hiển thị số dư, giao dịch thật do ví đã import ký.
6. Trong lúc chạy phải giữ trang hiện tại luôn mở. Đóng tab là không còn máy chủ nào đặt lệnh tiếp.

## Các bước thao tác

### 1. Vào trang quản lý vốn hóa và xác nhận mạng

Mở trang quản lý vốn hóa: [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)

Thanh điều hướng bên trái là 「Vốn hóa」, cột bên phải ghi 「Mô-đun này · Quản lý vốn hóa」. Tiêu đề trang là 「Quản lý vốn hóa」, DEX mặc định là PumpFun AMM. Địa chỉ cũ `https://sol.gtokentool.com/zh-CN/market/marketManagement` sẽ chuyển hướng về trang này.

Nhấp **Connect** ở góc phải trên để kết nối ví, xác nhận mạng là **Solana Mainnet** và ngôn ngữ là tiếng Trung. Ảnh trong bài đều là trạng thái trống khi chưa kết nối ví.

Phía trên trang có hai tab 「Quản lý vốn hóa」「Lịch sử chạy」, cùng nút 「Toàn màn hình」. Bên dưới là 「Báo cáo số liệu」 (có ghi 「Dữ liệu tự làm mới mỗi 40 giây」) và 「Kiểm tra số dư」.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Trang quản lý vốn hóa, bên trái là vốn hóa, DEX mặc định là PumpFun AMM"><figcaption><p>Vào quản lý vốn hóa từ lối 「Vốn hóa」, kết nối ví và xác nhận mạng là Solana Mainnet</p></figcaption></figure>

### 2. Chọn cặp token và DEX

Trong 「Cặp token」 (01), nhấp 「Chọn token mục tiêu」để điền token mục tiêu. 「Token cơ sở (token giá trị)」mặc định là SOL (ảnh hiển thị địa chỉ So11...1112). Nhấp vào sẽ mở cửa sổ 「Chọn token cơ sở」với danh sách: SOL / Wrapped SOL, USDC / USD Coin, USDT / USDT, USD1 / USD1, ANTFUN / ANTFUN.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-token-pair.png" alt="Cặp token: chọn token mục tiêu, token cơ sở là SOL, DEX là PumpFun AMM"><figcaption><p>Chọn token mục tiêu và token cơ sở. Lối 「Vốn hóa」mặc định DEX là PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-base-token.png" alt="Cửa sổ chọn token cơ sở"><figcaption><p>Chọn token cơ sở: SOL, USDC, USDT, USD1, ANTFUN</p></figcaption></figure>

「Chọn DEX」ở lối 「Vốn hóa」mặc định là PumpFun AMM. Menu thả xuống có 11 mục, nhãn lần lượt là: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe. Menu không có tên Letsbonk hay LetsBonk, cũng không có mục nào tên Raydium Auto, RaydiumV2, RaydiumV3, và trên trang không có ô 「loại pool」riêng.

Phần mô tả trong trang có nhắc Raydium Auto sẽ tự chọn pool trong AMM v4 / CPMM / CLMM; đó là cách nói trong phần mô tả, còn menu thả xuống không có mục 「Raydium Auto」. Câu hỏi thường gặp ghi rõ: khi chạy nhiều token cùng lúc, các token này phải dùng chung một loại pool.

Dưới cặp token có nhắc nhở 「Những điều cần biết khi dùng」: trượt giá khi mua không nên để quá cao, mua không nên quá nhanh, nếu không có nguy cơ bị bot sandwich tấn công; nếu có nhiều pool thanh khoản, hãy chọn đúng DEX tương ứng. Nền tảng không chịu trách nhiệm cho thiệt hại do cài đặt hay chọn pool sai. Hãy làm theo nhắc nhở trên trang.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Nửa đầu menu Chọn DEX"><figcaption><p>Nửa đầu Chọn DEX: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-b.png" alt="Nửa sau menu Chọn DEX"><figcaption><p>Nửa sau Chọn DEX: PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe</p></figcaption></figure>

### 3. Import ví

Trong 「Danh sách ví」 (06), các nút gồm 「Import ví」「Làm mới ví」「Xóa tất cả」「Bán tất cả」, cùng 「Chuyển tiền」「Thu gom」. Các cột của bảng: #, địa chỉ, số dư SOL, thao tác, mua, bán. Khi trống sẽ nhắc: chưa import ví, nhấp 「Import ví」để thêm. Cuối bảng hiển thị số ví đã import và số ví đã tick.

「Bán tất cả」dùng để bán token mục tiêu trong các ví đã chọn. Bài này chỉ nói công dụng của nút, không thực hiện 「Bán tất cả」. Nên nhấp 「Làm mới ví」trước mỗi lần dùng để xem số dư mới nhất. Đừng dán private key vào hướng dẫn hay chat.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-wallet-list.png" alt="Trạng thái trống của danh sách ví"><figcaption><p>Nhấp 「Import ví」để thêm. Chưa import thì danh sách trống</p></figcaption></figure>

### 4. Xem bốn chế độ trước, rồi cài tham số theo ví dụ 「Đẩy giá」

「Chế độ」 (02) có bốn lựa chọn: đẩy giá, xả hàng, bơm khối lượng giao dịch, volume chống kẹp. Lối Raydium cũng có bốn chế độ này.

* **Đẩy giá:** số tiền mặc định là 「Cố định」0.01 SOL, cũng chọn được 「Tất cả」「Ngẫu nhiên」「Phần trăm ngẫu nhiên」. Khoảng cách thực hiện (giây) mặc định 0 đến 1, trượt giá (%) mặc định 10, GAS mặc định chọn 「Mặc định」với giá trị 500000 (không phải 「Nhanh」). Cài đặt nâng cao mặc định tắt: đa luồng, nhiều token cùng lúc, hạn mức mua tối đa, số vòng đặt lệnh, mua rồi bán ngay. Không có ô 「giá mục tiêu」.
* **Xả hàng:** số tiền mặc định là 「Cố định」1000 (ảnh không có hậu tố SOL). Khoảng cách thực hiện, trượt giá và GAS giống đẩy giá. Cài đặt nâng cao mặc định tắt: đa luồng, nhiều token cùng lúc, số vòng đặt lệnh. Các bước chi tiết xem [Bán nhanh đa luồng vốn hóa](market-cap-multi-threaded-rapid-market-dumping.md).
* **Bơm khối lượng giao dịch:** xác suất mua (%) mặc định 50, xác suất bán (%) mặc định 50, số tiền mua (SOL) mặc định 0.01 đến 0.02, phần trăm số tiền bán (%) mặc định 40 đến 60, ngưỡng tối thiểu token bán () mặc định 1. Tham số thực hiện như trên. Cài đặt nâng cao mặc định tắt: đa luồng, nhiều token cùng lúc, số vòng đặt lệnh.
* **Volume chống kẹp:** các lựa chọn số tiền giống đẩy giá, mặc định cũng là 「Cố định」0.01 SOL. Cài đặt nâng cao mặc định tắt: đa luồng, nhiều token cùng lúc, dùng token làm phí, flash loan, số vòng đặt lệnh. Chi tiết xem [Vốn hóa chống kẹp Pump.fun](pump.fun-market-cap-anti-pinch-brush-amount.md).

Phần mô tả cài đặt nâng cao là: 「Các tính năng tùy chọn đều gom ở đây, mặc định thu gọn; không cần thì đừng động vào.」

Bài này lấy 「Đẩy giá」làm ví dụ: xác nhận chế độ là 「Đẩy giá」, kiểm tra số tiền, khoảng cách thực hiện, trượt giá và GAS, rồi mở cài đặt nâng cao nếu cần.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-buy.png" alt="Số tiền mặc định, tham số thực hiện và cài đặt nâng cao của chế độ đẩy giá"><figcaption><p>Ví dụ 「Đẩy giá」: mặc định cố định 0.01 SOL, khoảng cách 0 đến 1 giây, trượt giá 10%, GAS mặc định 500000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-sell.png" alt="Tham số mặc định của chế độ xả hàng"><figcaption><p>Toàn cảnh chế độ xả hàng. Các bước đầy đủ xem bài bán nhanh đa luồng vốn hóa</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-wash.png" alt="Tham số mặc định của chế độ bơm khối lượng giao dịch"><figcaption><p>Toàn cảnh chế độ bơm khối lượng giao dịch: xác suất mua bán, khoảng tiền mua, phần trăm tiền bán</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Tham số mặc định của chế độ volume chống kẹp"><figcaption><p>Toàn cảnh chế độ volume chống kẹp. Các bước đầy đủ xem bài vốn hóa chống kẹp</p></figcaption></figure>

### 5. Nhấp 「Bắt đầu」và xem nhật ký chạy

Trong 「Nhật ký chạy」 (07), các nút là 「Bắt đầu」và 「Dừng」. Khi chưa chọn token, 「Giá hiện tại」có thể hiển thị $ NaN. Ngoài ra còn có 「Xóa nhật ký」và 「Tra pool thanh khoản」 (bài này chỉ nói tên nút, không nhấp 「Tra pool thanh khoản」). Bên phải hiển thị 「Phí: 0.001 SOL」.

Sau khi nhấp 「Bắt đầu」, hãy giữ trang hiện tại luôn mở; cần kết thúc thì nhấp 「Dừng」. Kết quả chạy sẽ hiện trong nhật ký. Bài này không có ảnh kết quả chạy.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Nhật ký chạy: bắt đầu, dừng, phí 0.001 SOL"><figcaption><p>Nhấp 「Bắt đầu」. Phí là 0.001 SOL. Khi chưa chọn token, giá hiện tại có thể hiển thị $ NaN</p></figcaption></figure>

## Kết quả và lưu ý

* Lối 「Vốn hóa」, lối Raydium cùng các bài volume chống kẹp, xả hàng đều dùng chung một trang 「Quản lý vốn hóa」.
* Mỗi giao dịch từ mỗi ví chịu phí dịch vụ nền tảng 0.001 SOL, giá hội viên 0.0001 SOL; ngoài ra còn phí mạng, phí ưu tiên, phí sàn giao dịch và trượt giá.
* Đừng để trượt giá khi mua quá cao và cũng đừng mua quá nhanh, nếu không có nguy cơ bị bot sandwich tấn công. Nếu token có nhiều pool thanh khoản, hãy chọn đúng DEX tương ứng.
* Trong lúc chạy phải giữ trang hiện tại luôn mở. Đóng tab là không còn máy chủ nào đặt lệnh tiếp.
* Mỗi lệnh đều là giao dịch on-chain thật phát đi từ ví bạn đã import, để lại bản ghi công khai.
* Biểu mẫu và phần trợ giúp hiện tại không có nội dung về Token2022, Ultra, GMGN, RPC hay trượt giá thông minh, nên bài này không dùng lại các cách nói đó từ hướng dẫn cũ.

## Câu hỏi thường gặp

### Q: Có bắt buộc kết nối ví không? Chỉ import private key được không?

**A:** Ví kết nối dùng để xác thực tư cách hội viên và hiển thị số dư; giao dịch thật do ví đã import ký. Ví đã import vẫn phải tự có SOL để trả phí mạng và phí ưu tiên, khi mua còn cần token cơ sở. Đừng gửi private key cho bất kỳ ai.

### Q: Chạy một vòng tốn khoảng bao nhiêu?

**A:** Quản lý vốn hóa thu phí dịch vụ nền tảng 0.001 SOL cho mỗi giao dịch từ mỗi ví, giá hội viên 0.0001 SOL, cộng thêm phí mạng, phí ưu tiên, phí sàn và trượt giá. Hãy lấy theo 「Phí: 0.001 SOL」trên trang và phần mô tả 「Chi phí và gửi lệnh」trong trang.

### Q: Sao menu thả xuống không có Raydium Auto?

**A:** Phần mô tả trong trang có nhắc Raydium Auto sẽ tự chọn pool trong AMM v4 / CPMM / CLMM, nhưng menu 「Chọn DEX」không có mục 「Raydium Auto」. Hãy chọn theo nhãn trong menu, ví dụ Raydium AMM, Raydium CPMM hoặc Raydium CLMM.

### Q: Làm mới hoặc đóng trang thì sao?

**A:** Vòng lặp chạy ngay trong trang hiện tại. Rời trang là dừng. Tham số và lịch sử chạy có thể được lưu lại trên máy, nhưng đóng tab là không còn máy chủ nào đặt lệnh tiếp. Trong suốt quá trình chạy, hãy giữ tab luôn mở.

### Q: Các giao dịch này có công khai lên chuỗi không?

**A:** Có. Mỗi lệnh là một giao dịch hoán đổi on-chain thật, phát sinh phí thật và để lại bản ghi công khai.

### Q: Dùng volume chống kẹp, xả hàng, Bonk và lối Raydium thế nào?

**A:** Tất cả đều nằm trên cùng trang 「Quản lý vốn hóa」. Xem [Vốn hóa chống kẹp Pump.fun](pump.fun-market-cap-anti-pinch-brush-amount.md), [Bán nhanh đa luồng vốn hóa](market-cap-multi-threaded-rapid-market-dumping.md), [Bot vốn hóa Raydium](raydium-volume-bot.md). Bonk chỉ là một lựa chọn trong 「Chọn DEX」, không có trang riêng cho Bonk.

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
