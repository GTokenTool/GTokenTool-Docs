---
description: Mua token thẳng vào địa chỉ ví chỉ định, token không đi qua ví nguồn trước.
---

# Mua chỉ định

Mua chỉ định mua token thẳng vào các địa chỉ ví bạn điền, mỗi dòng một địa chỉ, token không đi qua ví nguồn trước. Có thể thanh toán bằng SOL, USDC hoặc USDT và tự chọn sàn giao dịch. Mỗi lệnh mua chịu phí dịch vụ 0.001 SOL, ghi ngay trong giao dịch mua đó. Sau khi thử một lần cho từng địa chỉ trong danh sách, bot tự dừng.

## Chuẩn bị

1. Một máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Địa chỉ token cần mua và địa chỉ các ví nhận token (mỗi dòng một địa chỉ).
3. Một ví nguồn. Trang này import bằng 「Private key」trong 「Ví nguồn」, không có nút nào tên 「Import cục bộ」. Tuyệt đối không gửi private key cho bất kỳ ai, cũng không để lộ trong chat hay ảnh chụp màn hình. Bài này không hiển thị ô private key đã điền.
4. Trong ví nguồn cần đủ token thanh toán (khi mở trang mặc định là SOL, có thể đổi sang USDC hoặc USDT) và đủ SOL để trả phí dịch vụ 0.001 SOL, phí mạng, cùng rent tạo tài khoản khi địa chỉ nhận chưa có tài khoản token.
5. Địa chỉ cũ `https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress` sẽ chuyển hướng về lối vào hiện tại.

## Các bước thao tác

### 1. Vào trang mua chỉ định và xác nhận mạng

Mở trang mua chỉ định: [https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress](https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress)

Nhấp **Connect** ở góc phải trên để kết nối ví, xác nhận mạng là **Solana Mainnet** và ngôn ngữ là tiếng Trung. Ảnh trong bài đều là trạng thái trống khi chưa kết nối ví.

<figure><img src="../../.gitbook/assets/en-solal-tb-enter.png" alt="Trang mua chỉ định, góc phải trên là Connect và Solana Mainnet"><figcaption><p>Vào trang mua chỉ định, kết nối ví và xác nhận mạng là Solana Mainnet</p></figcaption></figure>

### 2. Điền 「Token cần mua」, chọn token thanh toán và DEX

Trong 「01 Token cần mua」, điền địa chỉ token vào ô 「Token cần mua」, gợi ý trong ô là 「Nhập địa chỉ token」.

Token thanh toán có ba lựa chọn: SOL (native, mặc định khi mở trang), USDC stablecoin, USDT stablecoin.

「Chọn DEX」khi mở trang mặc định là Raydium CLMM. Menu thả xuống có 10 mục, nhãn lần lượt là: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump (trang chính thức), PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca. Phần mô tả trong trang có thể viết là Pump.fun, Boop.fun, nhưng trong các bước hãy lấy nhãn menu làm chuẩn. Chọn một DEX xong, 「Đường giao dịch hiện tại」sẽ hiển thị từ token thanh toán đến 「token mục tiêu」, kèm huy hiệu của sàn tương ứng.

Phần mô tả trong trang ghi rõ: trượt giá cố định 10% (1000 bps). Trang này không có ô nhập để đổi trượt giá.

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-top.png" alt="Token thanh toán và Chọn DEX, nửa đầu menu"><figcaption><p>Token thanh toán mặc định SOL; Chọn DEX mặc định Raydium CLMM. Nửa đầu menu gồm Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump (trang chính thức)</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-bottom.png" alt="Nửa sau menu Chọn DEX"><figcaption><p>Nửa sau menu còn có PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca</p></figcaption></figure>

### 3. Import ví nguồn

Trong 「02 Ví nguồn」, tên trường là 「Private key」, khi trống sẽ hiện huy hiệu 「Chưa import」, gợi ý trong ô là 「Nhập private key định dạng Base58」. Nút 「Đọc ví」bên phải chưa dùng được khi chưa import. Import thành công thì xem được địa chỉ ví, số dư SOL và số dư TOKEN.

Chỉ điền private key trên trang chính thức, không gửi private key cho bất kỳ ai. Ảnh trong bài giữ trạng thái chưa import, không hiển thị private key đã điền.

Toàn bộ chi phí do ví nguồn trả: phí dịch vụ 0.001 SOL mỗi lệnh mua, phí mạng, và rent khi địa chỉ nhận chưa có tài khoản token.

<figure><img src="../../.gitbook/assets/en-solal-tb-funding-wallet.png" alt="Ví nguồn: private key, chưa import, đọc ví"><figcaption><p>Ví nguồn import bằng 「Private key」. Chưa import thì hiện 「Chưa import」, nút 「Đọc ví」chưa dùng được</p></figcaption></figure>

### 4. Điền địa chỉ ví sẽ nhận token

Trong 「03 Tham số mua」, điền địa chỉ nhận vào ô 「Địa chỉ ví cần mua token」, gợi ý trong ô là 「Mỗi dòng một địa chỉ ví」. Bên dưới hiển thị 「Mỗi dòng một địa chỉ ví · số địa chỉ sau khi loại trùng」, khi trống là 0.

<figure><img src="../../.gitbook/assets/en-solal-tb-receivers.png" alt="Địa chỉ ví cần mua token, trạng thái trống"><figcaption><p>Mỗi dòng một địa chỉ nhận, số địa chỉ sau khi loại trùng hiển thị bên dưới</p></figcaption></figure>

### 5. Đặt số tiền mua

Mặc định 「Số tiền mua · Ngẫu nhiên」đang tắt, ô 「Số tiền mua」là 0.00001 SOL (giá trị cố định). Hãy sửa theo nhu cầu thực tế, đừng dùng nguyên giá trị mặc định trừ khi bạn thật sự muốn mua ít như vậy.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-default.png" alt="Số tiền mua cố định mặc định 0.00001 SOL"><figcaption><p>Mặc định tắt 「Số tiền mua · Ngẫu nhiên」, 「Số tiền mua」là 0.00001 SOL</p></figcaption></figure>

Nếu cần số tiền ngẫu nhiên, bật 「Số tiền mua · Ngẫu nhiên」rồi điền 「Nhỏ nhất」và 「Lớn nhất」. Phần mô tả trong trang ghi rõ: số tiền ngẫu nhiên chỉ bốc một lần, cả vòng này mọi địa chỉ dùng chung một con số; muốn số lượng chính xác thì dùng số tiền cố định.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-random.png" alt="Nhỏ nhất và lớn nhất sau khi bật Số tiền mua · Ngẫu nhiên"><figcaption><p>Bật 「Số tiền mua · Ngẫu nhiên」rồi điền nhỏ nhất và lớn nhất</p></figcaption></figure>

### 6. Nhấp 「Bắt đầu」và xem nhật ký thực thi

Trong 「04 Tham số thực hiện」, khi rảnh nút là 「Bắt đầu」, bên phải hiển thị 「Phí 0.001 SOL」. Các cột của 「Nhật ký thực thi」là #, thời gian, địa chỉ ví, HASH. Khi trống sẽ nhắc: 「Mỗi lần thực hiện sẽ hiện ở đây kèm ví, thời gian và mã giao dịch.」

Sau khi nhấp 「Bắt đầu」, các địa chỉ sẽ được mua lần lượt theo thứ tự. Mua xong địa chỉ cuối cùng là tự dừng; phần mô tả trong trang ghi rõ có thể dừng giữa chừng. Dòng nào thất bại sẽ được ghi vào nhật ký rồi chuyển sang địa chỉ tiếp theo. Hãy giữ trang hiện tại luôn mở cho đến khi nhiệm vụ kết thúc. Bài này không có ảnh kết quả chạy.

<figure><img src="../../.gitbook/assets/en-solal-tb-execution.png" alt="Tham số thực hiện: bắt đầu, phí 0.001 SOL, nhật ký thực thi trống"><figcaption><p>Nhấp 「Bắt đầu」. Phí là 0.001 SOL, nhật ký thực thi hiển thị dòng mô tả khi trống</p></figcaption></figure>

## Kết quả và lưu ý

* Token được mua thẳng vào các địa chỉ nhận bạn liệt kê, không chuyển vào ví nguồn rồi mới chuyển ra.
* Mỗi lệnh mua chịu phí dịch vụ 0.001 SOL, ghi ngay trong giao dịch mua đó; ngoài ra còn phí mạng Solana. Khi địa chỉ nhận chưa có tài khoản token, rent tạo tài khoản cũng do ví nguồn trả.
* Trượt giá cố định 10% (1000 bps), trang này không đổi được trượt giá.
* Đừng gửi private key của ví nguồn cho bất kỳ ai, cũng đừng để lộ trong ảnh chụp màn hình.
* Trong lúc nhiệm vụ chạy, hãy giữ trang hiện tại luôn mở. Mỗi lệnh đều là giao dịch on-chain thật.

## Câu hỏi thường gặp

### Q: Mua chỉ định thu phí thế nào?

**A:** Mỗi lệnh mua chịu phí dịch vụ 0.001 SOL, ghi ngay trong giao dịch mua đó. Ngoài ra còn phí mạng Solana; khi địa chỉ nhận chưa có tài khoản token, rent tạo tài khoản do ví nguồn trả.

### Q: Thanh toán bằng token nào? Hỗ trợ DEX nào?

**A:** Token thanh toán là SOL, USDC hoặc USDT, mặc định là SOL khi mở trang. Nhãn trong Chọn DEX gồm: Raydium AMM, Raydium CPMM, Raydium CLMM (mặc định), Bonk, Pump (trang chính thức), PumpFun Swap, BoopFun, Moonit, Meteora (Believe) và Orca. Trượt giá cố định 10%.

### Q: Trang có nút 「Import cục bộ」không?

**A:** Không. Khu ví nguồn chỉ có 「Private key」, huy hiệu 「Chưa import」, gợi ý 「Nhập private key định dạng Base58」và nút 「Đọc ví」chưa dùng được khi chưa import.

### Q: Bật số tiền ngẫu nhiên thì mỗi địa chỉ một số khác nhau đúng không?

**A:** Không. Khoảng giá trị chỉ được bốc một lần trước lệnh đầu tiên, cả vòng này mọi địa chỉ dùng chung con số đó. Muốn số lượng chính xác thì dùng số tiền cố định.

### Q: Một địa chỉ bị lỗi thì sao?

**A:** Dòng đó sẽ được đánh dấu thất bại trong nhật ký, rồi chuyển sang địa chỉ tiếp theo. Chỉ khi chạy hết địa chỉ cuối cùng hoặc bạn dừng giữa chừng thì cả vòng mới kết thúc.

### Q: Private key của ví nguồn có bị tải lên không?

**A:** Chỉ điền trên trang chính thức. Không gửi private key cho bất kỳ ai. Bài này không hiển thị ô private key đã điền.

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
