---
description: Theo dõi lệnh mua của token theo quy tắc tùy chỉnh, rồi cảnh báo qua Telegram hoặc tự động đóng băng.
---

# Đóng băng tự động Solana

Đóng băng tự động sẽ theo dõi token Solana bạn chọn và xử lý các tài khoản nắm giữ thỏa điều kiện theo quy tắc; cũng có thể gửi cảnh báo qua Telegram trước để bạn xác nhận. Có thể để một ví theo dõi toàn bộ hàng đợi token, hoặc ghép từng ví với từng token theo thứ tự. Sau khi khởi động, hãy giữ trang hiện tại luôn mở.

## Chuẩn bị

1. Một máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Địa chỉ token cần theo dõi.
3. Ví dùng để thực hiện đóng băng, cần import trong 「Ví thực thi đóng băng」. Tuyệt đối không gửi private key cho bất kỳ ai, cũng không để lộ trong chat hay ảnh chụp màn hình.
4. Trong ví theo dõi cần đủ SOL và token, cùng một ít USDC. Phần 「Mô tả」của trang ghi rõ: hiện hỗ trợ thêm và theo dõi pool thanh khoản USDC của Raydium CLMM.
5. Nếu cần nhận cảnh báo Telegram, hãy chuẩn bị ID nhóm trước theo [Cài cảnh báo đóng băng tự động](set-up-auto-freeze-broadcasts-tutorial.md). 「Thông báo Telegram」ở trang này mặc định tắt, cần bật thủ công.
6. Trang hiển thị phí 5%; phí mạng và phí ưu tiên của Solana tính riêng.

## Các bước thao tác

### 1. Vào trang đóng băng tự động và kết nối ví

Mở trang đóng băng tự động: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Nhấp **Connect** ở góc phải trên để kết nối ví và xác nhận mạng là **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/autofreeze-enter.png" alt="Trang đóng băng tự động, góc phải trên là Connect và Solana Mainnet"><figcaption><p>Vào trang đóng băng tự động, kết nối ví và xác nhận mạng là Solana Mainnet</p></figcaption></figure>

### 2. Chọn chế độ theo dõi

Trong 「Cài đặt theo dõi」, chọn chế độ. Trang mặc định chọn 「Theo dõi một-nhiều」và ghi rõ: chỉ cần chọn một ví là có thể theo dõi toàn bộ token đã chọn. 「Theo dõi nhiều-nhiều」thì ví và token ghép theo cặp, ví thứ 1 ứng với token thứ 1, cứ thế tiếp tục. Khi mọi token dùng chung một ví ký thì chọn 「một-nhiều」; khi mỗi token cần ví riêng thì chọn 「nhiều-nhiều」.

<figure><img src="../../.gitbook/assets/b2-autofreeze-monitor-settings.png" alt="Cài đặt theo dõi: theo dõi một-nhiều, đóng băng tự động, tự gắn theo dõi, cài đặt nâng cao"><figcaption><p>Mặc định 「Theo dõi một-nhiều」. Đóng băng tự động và tự gắn theo dõi mặc định tắt</p></figcaption></figure>

### 3. Bật 「Đóng băng tự động」và 「Tự gắn theo dõi」khi cần

「Đóng băng tự động」mặc định tắt, phần mô tả là: mặc định đóng băng bán tự động qua bot TG.

「Tự gắn theo dõi」mặc định tắt, phần mô tả là: cần dùng cùng công cụ tạo lập thị trường tự động, bật lên là tự đồng bộ thông tin token và gắn theo dõi, không phải chạy tay; trước khi dùng nên xóa hết danh sách token. Nếu bạn không dùng công cụ tạo lập thị trường tự động đi kèm, hãy để tắt.

Đóng băng tự động và cảnh báo Telegram là hai công tắc độc lập, có thể chỉ bật một, hoặc bật cả hai.

### 4. Mở 「Cài đặt nâng cao」khi cần (không bắt buộc)

「Cài đặt nâng cao」được đánh dấu là không bắt buộc, mặc định thu gọn. Mở ra sẽ cài được thông báo, điều kiện kích hoạt và danh sách trắng.

**Thông báo Telegram:** trang này mặc định tắt. Bật lên sẽ hiện 「ID nhóm」, gợi ý trong ô là 「Nhập ID nhóm Telegram của bạn」. Cách lấy ID nhóm và mời bot thông báo xem [Cài cảnh báo đóng băng tự động](set-up-auto-freeze-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Thông báo Telegram và ID nhóm sau khi bật"><figcaption><p>Thông báo Telegram ở trang này mặc định tắt, bật lên rồi điền 「ID nhóm」</p></figcaption></figure>

**Điều kiện kích hoạt:** mặc định kích hoạt tất cả. 「Lọc theo quy mô lệnh mua」mặc định tắt. Bật lên sẽ hiện 「Số SOL mua ≥」và 「Số TOKEN mua ≥」, gợi ý là 「Không đặt điều kiện này thì để trống」. Ở đây không có trường USDC.

<figure><img src="../../.gitbook/assets/b4-autofreeze-trigger-fields.png" alt="Lọc theo quy mô lệnh mua: số SOL mua và số TOKEN mua"><figcaption><p>Bật 「Lọc theo quy mô lệnh mua」rồi đặt điều kiện theo số SOL mua hoặc số TOKEN mua</p></figcaption></figure>

**Danh sách trắng đóng băng:** địa chỉ đã có trong danh sách trắng sẽ không bị đóng băng. Bật lên rồi điền theo gợi ý 「Mỗi dòng một địa chỉ ví」.

<figure><img src="../../.gitbook/assets/b5-autofreeze-whitelist-empty.png" alt="Danh sách trắng đóng băng, gợi ý mỗi dòng một địa chỉ ví"><figcaption><p>Danh sách trắng đóng băng: mỗi dòng một địa chỉ ví</p></figcaption></figure>

**Chọn DEX / tuyến pool thanh khoản:** giá trị mặc định là PumpFun Swap, các lựa chọn trong menu hiện là Raydium CLMM và PumpFun Swap. Trong khi đó phần 「Mô tả」của trang lại ghi: 「Hiện hỗ trợ thêm và theo dõi pool thanh khoản USDC của Raydium CLMM, hãy chắc chắn ví theo dõi có đủ SOL và token, cùng một ít USDC.」và 「Muốn bổ sung token, hãy tắt theo dõi trước. Nếu tắt không được, hãy làm mới trang.」Menu có PumpFun Swap nhưng phần mô tả hiện chỉ nhắc Raydium CLMM. Hãy căn theo pool bạn thực sự muốn theo dõi, chọn DEX tương ứng trên trang và để ý nhắc nhở trong 「Mô tả」.

<figure><img src="../../.gitbook/assets/b6-autofreeze-dex-dropdown.png" alt="Menu chọn DEX: Raydium CLMM và PumpFun Swap"><figcaption><p>Chọn DEX hiện có Raydium CLMM và PumpFun Swap, mặc định là PumpFun Swap</p></figcaption></figure>

### 5. Thêm token vào hàng đợi token

「Hàng đợi token」có các nút 「Thêm token」「Xóa mục đã chọn」「Chạy mục đã chọn」「Dừng mục đã chọn」. Các cột của bảng gồm: địa chỉ token, bắt lệnh mua, trạng thái. Khi hàng đợi trống sẽ nhắc: hàng đợi chưa có token, hãy thêm hoặc import hàng loạt trước; nhập địa chỉ token, mỗi dòng một địa chỉ.

Nhấp 「Thêm token」hoặc 「+ Thêm token」, cửa sổ 「Thêm theo dõi token」hiện ra giống trang bán theo dõi: nhập địa chỉ token mỗi dòng một địa chỉ, cuối cửa sổ hiển thị số địa chỉ sau khi loại trùng, có thể 「Xóa hết」hoặc 「Xác nhận」.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Cửa sổ thêm theo dõi token"><figcaption><p>Thêm token vào hàng đợi token, mỗi dòng một địa chỉ</p></figcaption></figure>

Muốn bổ sung token, hãy tắt theo dõi trước. Nếu tắt không được, hãy làm mới trang.

### 6. Import ví thực thi đóng băng

Trong 「Ví thực thi đóng băng」, nhấp 「Import ví」. Ngoài ra còn có 「Làm mới ví」「Xóa tất cả」, cùng 「Chuyển tiền」「Thu gom」. Các cột của bảng gồm: #, địa chỉ, số dư SOL, token cơ sở, thao tác. Khi trống sẽ nhắc: chưa import ví, nhấp 「Import ví」để thêm. Trang ghi rõ: 「Hãy import theo nhu cầu, có thể import trùng ví.」

Ở chế độ một-nhiều, mọi token đã chọn dùng chung một ví ký. Ở chế độ nhiều-nhiều, ví thứ 1 ứng với token thứ 1, số ví được tick không được vượt quá số token đã chọn; khi bỏ bớt token, các ví vượt hạn mức sẽ tự bỏ tick.

<figure><img src="../../.gitbook/assets/b8-autofreeze-wallets-empty.png" alt="Trạng thái trống của ví thực thi đóng băng"><figcaption><p>Import ví thực thi đóng băng. Chưa import thì danh sách trống</p></figcaption></figure>

### 7. Nhấp 「Chạy mục đã chọn」và giữ trang mở

Trước tiên tick token cần theo dõi và ví tương ứng, kiểm tra quy tắc theo dõi rồi nhấp 「Chạy mục đã chọn」. Cần dừng thì nhấp 「Dừng mục đã chọn」. Trong lúc chạy hãy giữ trang hiện tại luôn mở.

Khi chưa có sự kiện, nhật ký thực thi sẽ nhắc rằng sau khi khởi động có thể xem các lệnh mua bắt được và kết quả. Có thể dùng 「Xóa nhật ký」để xóa bản ghi. Bên dưới nhật ký ghi 「Phí: 5%」.

<figure><img src="../../.gitbook/assets/b9-autofreeze-run-and-logs.png" alt="Hàng đợi token và nhật ký thực thi, phí 5%"><figcaption><p>Nhấp 「Chạy mục đã chọn」trong hàng đợi token và xem kết quả ở nhật ký thực thi. Phía dưới ghi phí 5%</p></figcaption></figure>

Nếu đã bật thông báo Telegram, nhóm cũng sẽ nhận cảnh báo. Ảnh dưới chỉ để đối chiếu định dạng tin nhắn, không phải kết quả của lần thao tác này.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Mẫu cảnh báo đóng băng tự động trên Telegram"><figcaption><p>Mẫu định dạng cảnh báo Telegram (không phải kết quả lần này)</p></figcaption></figure>

## Kết quả và lưu ý

* Trong lúc chạy phải giữ trang hiện tại luôn mở, nếu không việc theo dõi có thể bị ngắt.
* Đóng băng tự động và cảnh báo Telegram độc lập với nhau, có thể chỉ bật một hoặc bật cả hai.
* Trang hiển thị phí 5%; phí mạng và phí ưu tiên của Solana tính riêng.
* 「Chọn DEX」hiện gồm PumpFun Swap và Raydium CLMM, nhưng 「Mô tả」hiện chỉ nhắc pool thanh khoản USDC của Raydium CLMM. Hãy đọc cả hai chỗ, chọn theo pool bạn muốn theo dõi và đừng bỏ qua nhắc nhở chuẩn bị vốn trong 「Mô tả」.
* Muốn bổ sung token thì tắt theo dõi trước; tắt không được thì làm mới trang.

## Câu hỏi thường gặp

### Q: Đóng băng tự động thu phí thế nào?

**A:** Trang hiển thị phí dịch vụ 5%. Phí mạng và phí ưu tiên của Solana tính riêng.

### Q: Đóng băng tự động hỗ trợ những pool nào?

**A:** Các lựa chọn trong 「Chọn DEX / tuyến pool thanh khoản」hiện là Raydium CLMM và PumpFun Swap, giá trị mặc định là PumpFun Swap. Phần 「Mô tả」của trang ghi thêm: hiện hỗ trợ thêm và theo dõi pool thanh khoản USDC của Raydium CLMM. Hãy xem cả hai chỗ này.

### Q: Cài cảnh báo Telegram thế nào?

**A:** Xem [Cài cảnh báo đóng băng tự động](set-up-auto-freeze-broadcasts-tutorial.md). Trên trang này mở 「Cài đặt nâng cao」, bật 「Thông báo Telegram」và điền ID nhóm. Đóng băng tự động và cảnh báo Telegram là hai công tắc độc lập.

### Q: Một-nhiều và nhiều-nhiều khác nhau thế nào?

**A:** Ở chế độ một-nhiều, một ví ký theo dõi toàn bộ token đã chọn; ở chế độ nhiều-nhiều, ví thứ 1 ứng với token thứ 1 và số ví được tick không được vượt quá số token đã chọn.

### Q: Chế độ nhiều-nhiều có tick được nhiều ví hơn số token không?

**A:** Không. Số ví được tick thay đổi theo số token đã chọn; khi bỏ bớt token, các ví vượt hạn mức sẽ tự bỏ tick.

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
