---
description: Theo dõi lệnh mua của token chỉ định và tự động bán theo quy tắc đặt trước.
---

# Bot bán theo dõi Solana

Bot bán theo dõi sẽ theo dõi lệnh mua của token Solana bạn chọn và thực hiện bán theo quy tắc bán. Có thể để một ví theo dõi toàn bộ token đã chọn, hoặc ghép từng ví với từng token theo thứ tự. Sau khi khởi động, hãy giữ trang hiện tại luôn mở.

## Chuẩn bị

1. Một máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Địa chỉ token cần theo dõi. Trong 「Quy tắc bán」ở trang hiện tại, tuyến pool thanh khoản là RAYDIUM CLMM (hiện được hỗ trợ), token cơ sở là USDC.
3. Ví dùng để thực hiện bán, cần import ở mục 「Ví thực thi」. Trang ghi rõ 「Phiên cục bộ · không lưu giữ private key」. Tuyệt đối không gửi private key cho bất kỳ ai, cũng không để lộ private key trong chat hay ảnh chụp màn hình.
4. Trong ví thực thi cần có đủ SOL (trả phí mạng và phí ưu tiên), token cần bán và một ít USDC.
5. Nếu muốn gửi kết quả bán về Telegram, hãy chuẩn bị ID nhóm trước theo [Cài cảnh báo bán theo dõi](set-up-follow-up-selling-broadcasts-tutorial.md).
6. Trang hiển thị phí giao dịch bán 5%.

## Các bước thao tác

### 1. Vào trang bot bán theo dõi và kết nối ví

Mở trang bot bán theo dõi: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Nhấp **Connect** ở góc phải trên để kết nối ví, và xác nhận mạng là **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="Trang bot bán theo dõi, góc phải trên là Connect và Solana Mainnet"><figcaption><p>Vào trang bot bán theo dõi, kết nối ví và xác nhận mạng là Solana Mainnet</p></figcaption></figure>

### 2. Chọn chế độ theo dõi và thêm token

Trong 「Token theo dõi」, chọn chế độ. Trang mặc định chọn 「Theo dõi nhiều-nhiều」: ví và token ghép theo cặp, ví thứ 1 ứng với token thứ 1, cứ thế tiếp tục. 「Theo dõi một-nhiều」thì chỉ cần chọn một ví là có thể theo dõi toàn bộ token đã chọn.

Khi chưa có token, danh sách sẽ hiện 「Chưa có token. Thêm một địa chỉ token để tạo nhiệm vụ theo dõi đầu tiên.」

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="Token theo dõi: theo dõi một-nhiều và nhiều-nhiều, danh sách trống"><figcaption><p>Chọn 「Theo dõi một-nhiều」hoặc 「Theo dõi nhiều-nhiều」rồi thêm token</p></figcaption></figure>

Nhấp 「+ Thêm token」, trong cửa sổ 「Thêm theo dõi token」điền theo gợi ý 「Nhập địa chỉ token, mỗi dòng một địa chỉ」. Cuối cửa sổ hiển thị số địa chỉ sau khi loại trùng. Có thể nhấp 「Xóa hết」để điền lại, hoặc nhấp 「Xác nhận」để thêm.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Cửa sổ thêm theo dõi token"><figcaption><p>Nhập địa chỉ token, mỗi dòng một địa chỉ, xác nhận để thêm</p></figcaption></figure>

### 3. Cài quy tắc bán

Trong 「Quy tắc bán」, tuyến pool thanh khoản hiện là RAYDIUM CLMM và có nhãn 「hiện được hỗ trợ」; token cơ sở là USDC.

「Lọc theo quy mô lệnh mua」và 「Bán sạch rồi chuyển sang bán theo dõi」có thể bật khi cần. Bật 「Lọc theo quy mô lệnh mua」thì điền được 「Số USDC tối thiểu」và 「Số token tối thiểu」, để trống nghĩa là không giới hạn. Bật 「Bán sạch rồi chuyển sang bán theo dõi」thì điền được 「Ngưỡng USDC」: khi đạt ngưỡng đã đặt, bot bán sạch toàn bộ vị thế một lần rồi tiếp tục bám các lệnh mua sau đó. Không bật lọc thì bot theo dõi mọi lệnh mua bắt được.

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="Quy tắc bán: RAYDIUM CLMM, token cơ sở USDC"><figcaption><p>Quy tắc bán: tuyến pool thanh khoản RAYDIUM CLMM, token cơ sở USDC</p></figcaption></figure>

### 4. Cài thông báo Telegram (tùy chọn)

「Thông báo và hạ tầng」là phần tùy chọn, để trống vẫn theo dõi bình thường. Trang bán theo dõi mặc định bật 「Thông báo Telegram」. Điền ID nhóm Telegram của bạn vào ô 「ID nhóm」, gợi ý trong ô là 「Nhập ID nhóm Telegram của bạn」. Cách lấy ID nhóm và mời bot thông báo xem [Cài cảnh báo bán theo dõi](set-up-follow-up-selling-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Thông báo Telegram và ID nhóm"><figcaption><p>Trang bán theo dõi mặc định bật thông báo Telegram, điền ID nhóm vào ô 「ID nhóm」</p></figcaption></figure>

### 5. Import ví thực thi

Trong 「Ví thực thi」, nhấp 「Import ví」. Ngoài ra còn có 「Làm mới ví」「Xóa tất cả」, cùng 「Chuyển tiền」「Thu gom」. Các cột của bảng gồm: #, địa chỉ, số dư SOL, số dư USDC, thao tác. Khi danh sách trống sẽ hiện: chưa import ví, nhấp 「Import ví」để thêm. Trang ghi rõ: 「Hãy import theo nhu cầu, có thể import trùng ví.」

Nên nhấp 「Làm mới ví」trước mỗi lần dùng để xem số dư mới nhất. Đừng dán private key vào hướng dẫn hay chat.

Ở chế độ một-nhiều, một ví theo dõi toàn bộ token đã chọn. Ở chế độ nhiều-nhiều, ví thứ 1 ứng với token thứ 1; phần câu hỏi thường gặp của trang yêu cầu số ví được tick phải bằng số token đã chọn, phần hướng dẫn sử dụng còn ghi số ví được tick không được vượt quá số token đã chọn.

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="Trạng thái trống của ví thực thi"><figcaption><p>Import ví thực thi. Chưa import thì danh sách trống</p></figcaption></figure>

### 6. Kiểm tra điều kiện trước khi khởi động, nhấp 「Khởi động token chưa theo dõi」

Trong 「Khởi động theo dõi」, xem 「Kiểm tra trước khi khởi động」. Khi chưa sẵn sàng, trang sẽ nhắc riêng: token 「chọn ít nhất một」, phần ví 「hãy import ví」, phía quy tắc bán hiển thị 「mỗi lệnh mua bắt được」. Khi kiểm tra đạt, nhấp 「Khởi động token chưa theo dõi」. Cần dừng thì nhấp 「Dừng mục đã chọn」.

Khi chưa chuẩn bị xong token và ví, nút 「Khởi động token chưa theo dõi」sẽ không dùng được.

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="Kiểm tra trước khi khởi động, khởi động token chưa theo dõi, dừng mục đã chọn"><figcaption><p>Kiểm tra điều kiện trước khi khởi động rồi nhấp 「Khởi động token chưa theo dõi」</p></figcaption></figure>

### 7. Giữ trang mở và xem nhật ký thực thi

Sau khi khởi động, hãy giữ trang hiện tại luôn mở. Khi chưa có sự kiện, nhật ký thực thi hiển thị: 「Chưa có sự kiện. Sau khi khởi động theo dõi, các lệnh mua bắt được, kết quả bán và liên kết giao dịch sẽ hiện ở đây.」Có thể dùng 「Xóa nhật ký」để xóa bản ghi. Bên dưới nhật ký có ghi 「Phí giao dịch bán · 5%」và 「Phiên cục bộ · không lưu giữ private key」.

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="Nhật ký thực thi trống, phía dưới hiển thị phí giao dịch bán 5%"><figcaption><p>Nhật ký thực thi. Phía dưới ghi phí giao dịch bán 5%, phiên cục bộ và không lưu giữ private key</p></figcaption></figure>

Nếu đã cài thông báo Telegram, nhóm cũng sẽ nhận tin nhắn liên quan đến lệnh bán. Ảnh dưới chỉ để đối chiếu định dạng tin nhắn, không phải kết quả của lần thao tác này.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Mẫu tin nhắn bán trên Telegram"><figcaption><p>Mẫu định dạng thông báo Telegram (không phải kết quả lần này)</p></figcaption></figure>

## Kết quả và lưu ý

* Mỗi lệnh bán đều là giao dịch on-chain thật. Trước khi khởi động, hãy kiểm tra chế độ theo dõi, quy tắc bán, ngưỡng và cách ghép ví.
* Trong lúc chạy phải giữ trang hiện tại luôn mở, nếu không việc theo dõi có thể bị ngắt.
* Phí giao dịch bán là 5%.
* Chế độ một-nhiều và nhiều-nhiều ghép ví khác nhau, hãy xác nhận chế độ hiện tại trước khi import hoặc tick ví.

## Câu hỏi thường gặp

### Q: Bot bán theo dõi thu phí thế nào?

**A:** Trang hiển thị phí dịch vụ 5% (phí giao dịch bán 5%).

### Q: Bot bán theo dõi dùng những ví nào?

**A:** Ở chế độ một-nhiều, một ví theo dõi toàn bộ token đã chọn; ở chế độ nhiều-nhiều, ví thứ 1 ứng với token thứ 1 và số ví được tick phải bằng số token đã chọn.

### Q: Bot bán theo dõi có tự bán không?

**A:** Có. Khi quy tắc bán hiện tại được kích hoạt, bot sẽ tự động bán. Mỗi lệnh bán là giao dịch on-chain thật, nên trước khi khởi động hãy kiểm tra điều kiện kích hoạt, ngưỡng và cách ghép ví.

### Q: Hiện hỗ trợ những pool nào?

**A:** Trong 「Quy tắc bán」hiện tại, tuyến pool thanh khoản là RAYDIUM CLMM (hiện được hỗ trợ), token cơ sở là USDC.

### Q: Cài thông báo Telegram thế nào?

**A:** Xem [Cài cảnh báo bán theo dõi](set-up-follow-up-selling-broadcasts-tutorial.md). Trên trang này bật 「Thông báo Telegram」và điền ID nhóm là xong.

### Q: Nền tảng có giữ private key của tôi không?

**A:** Trang ghi rõ 「Phiên cục bộ · không lưu giữ private key」. Chỉ thao tác ở mục 「Import ví」trên trang chính thức, và không gửi private key cho bất kỳ ai.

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
