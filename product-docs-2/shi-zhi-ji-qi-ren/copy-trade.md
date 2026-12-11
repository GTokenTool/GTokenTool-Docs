---
description: "Copy trade: theo dõi toàn bộ pool V2/V3 của một token, tự sao chép mua bán on-chain theo danh sách trắng, khoảng tiền, tỷ lệ và hướng"
---

# Copy trade

Copy trade không theo tài khoản của một KOL mà theo **toàn bộ pool V2/V3** của một token trên các sàn (PancakeSwap, Uniswap và bản triển khai trên từng chuỗi). Pool có một lệnh mua bán khớp luật thì phía bạn sao chép theo tỷ lệ; cũng có thể làm ngược: người khác mua bạn bán, người khác bán bạn mua.

Vài thiết lập then chốt: danh sách trắng quyết định 「theo ai」, khoảng tiền quyết định 「lệnh lớn cỡ nào mới theo」, tỷ lệ quyết định 「theo bao nhiêu」, hướng quyết định 「theo mua hay theo bán」. Khớp luật là gửi giao dịch ngay, không xác nhận lần hai, nên mặc định khá thận trọng; thử lượng nhỏ trước rồi mới tăng.

Ví thực thi dùng lại bộ đã nhập trong [bot vốn hóa](market-cap-robot.md), không bảo trì riêng; copy trade là trang độc lập, chuyển sang trang khác trong site không dừng.

## Chuẩn bị

1. Ví trình duyệt, chuyển mạng sang chuỗi copy trade hỗ trợ: BNB Chain, testnet BSC, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, Arc; chuỗi khác báo 「chưa hỗ trợ copy trade trên chuỗi này」. Cách cài xem [Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Ví thực thi: tạo/nhập trong bảng ví của [bot vốn hóa](market-cap-robot.md) hoặc 「Quản lý ví」trang này. Mỗi ví chuẩn bị ba phần tiền: số tiền copy, phí dịch vụ 5%, dự phòng Gas ít nhất 0.001 coin gốc.
3. Token đã có pool trên sàn V2/V3 như PancakeSwap / Uniswap. Điền địa chỉ hợp đồng, trang tự tìm pool, không cần tìm địa chỉ pool tay.
4. Phí: mỗi lệnh thu **5%** giá trị khớp, đơn vị là coin định giá (pool coin gốc là BNB, pool USDT là USDT); lệnh mua trừ từ ví, lệnh bán trừ từ tiền thu được. Không phí cố định theo chuỗi, không mở hội viên vẫn dùng.

## Các bước thao tác

### 1. Mở trang copy trade và kết nối ví

Mở [Copy trade](https://www.gtokentool.com/bot/follow?chainId=56), xác nhận menu mạng đầu trang là BNB Chain, nhấp 「Kết nối ví」góc phải trên, chọn **Injected** (ví tiện ích như MetaMask). Kết nối mới thấy ví thực thi và gửi được giao dịch.

<figure><img src="../.gitbook/assets/en-ct-01-connect-injected.png" alt=""><figcaption><p>Chọn Injected khi kết nối ví</p></figcaption></figure>

### 2. Chọn DEX, điền địa chỉ token, chọn mức phí

Trong 「Cài đặt copy trade」chọn DEX (BNB Chain có PancakeSwap V2/V3, Uniswap V2/V3), rồi dán địa chỉ hợp đồng token cần theo. Điền xong bảng tự tìm pool và thanh tóm tắt hiển thị cặp giao dịch, giá tham chiếu và pool đang theo dõi.

Chọn DEX V3 thì còn chọn mức phí: PancakeSwap V3 0.01% / 0.05% / 0.25% / 1%, Uniswap V3 0.01% / 0.05% / 0.3% / 1%; mức không có pool sẽ xám. Giá khác nhau theo mức, theo mức nào do bạn chọn. 「Coin định giá (bể gốc)」để trống là pool coin gốc (BNB), cũng chọn được USDT…

<figure><img src="../.gitbook/assets/en-ct-02-dex-token-pool.png" alt=""><figcaption><p>Chọn DEX, điền địa chỉ token, bảng tự tìm cặp và pool theo dõi</p></figcaption></figure>

### 3. Đặt danh sách trắng, khoảng tiền và hướng

**Danh sách trắng** mỗi dòng một địa chỉ, chỉ theo các địa chỉ này; để trống là không giới hạn, nhưng sẽ tính mọi lệnh trong pool (trang nhắc đỏ). **Địa chỉ loại trừ** là không theo; ví thực thi tự được thêm vào để tránh tự theo mình.

**Khoảng tiền theo dõi** điền theo coin định giá (pool coin gốc là BNB); lệnh nguồn dưới mức thấp hoặc trên mức cao đều không theo; để trống mức cao là không giới hạn. **Tỷ lệ copy** là phần trăm số lượng lệnh nguồn, 1–500: theo mua tính theo BNB lệnh nguồn đã tiêu, nguồn mua 1 BNB, tỷ lệ 100% theo 1 BNB, 10% theo 0.1 BNB; theo bán tính theo số token nguồn bán. **Bảo vệ trượt giá** tính mức nhận tối thiểu, mặc định 10%.

Cuối cùng chọn hướng: lệnh mua có thể 「theo mua」hoặc 「đảo bán」, lệnh bán có thể 「theo bán」hoặc 「đảo mua」, hai công tắc có thể chỉ bật một. Lưu ý ghi ngay dưới: khớp luật là gửi giao dịch ngay, không xác nhận lần hai, mỗi lệnh thu 5% giá trị khớp.

<figure><img src="../.gitbook/assets/en-ct-03-rules-whitelist-ratio.png" alt=""><figcaption><p>Danh sách trắng, khoảng tiền, tỷ lệ, trượt giá và hướng mua bán</p></figcaption></figure>

### 4. Chuẩn bị ví thực thi

Mở thẻ 「Ví thực thi」, đây là bộ ví dùng chung với bot vốn hóa, bảng gồm địa chỉ / số dư coin gốc / số dư token / thứ tự copy. Copy trade luân phiên các ví theo thứ tự; mỗi ví phải đủ 「số tiền + phí 5%」và chừa coin gốc làm Gas.

Thiếu ví hoặc muốn đổi bộ, nhấp 「Quản lý ví」bên phải thẻ để mở 「Ví bot」, nhập khóa riêng hoặc tạo ví mới; đang chạy không đổi được bộ ví, phải dừng trước.

<figure><img src="../.gitbook/assets/en-ct-04-execution-wallets.png" alt=""><figcaption><p>Ví thực thi: địa chỉ, số dư và thứ tự copy</p></figcaption></figure>

### 5. Khởi động copy trade

Nhấp 「Khởi động copy trade」để bắt đầu theo dõi. Trong lúc chạy, đầu bảng hiện thanh đỏ 「Copy trade đang chạy」kèm bốn bộ đếm quét / khớp / thực thi / bỏ qua; cấu hình bị khóa, muốn sửa thì nhấp 「Dừng copy trade」. Chuyển trang khác trong site không dừng; đóng hoặc làm mới trang, đổi chuỗi sẽ dừng.

<figure><img src="../.gitbook/assets/en-ct-05-start-run.png" alt=""><figcaption><p>Nhấp 「Khởi động copy trade」để theo dõi lệnh trong pool</p></figcaption></figure>

## Kết quả và lưu ý

Sau khi chạy, nhật ký ghi từng dòng: cặp giao dịch và số pool theo dõi, thiết lập thực tế, lý do từng lệnh copy hoặc bỏ qua.

<figure><img src="../.gitbook/assets/en-ct-06-running-log.png" alt=""><figcaption><p>Nhật ký: pool theo dõi, thiết lập hiệu lực và lệnh bị lọc</p></figcaption></figure>

* Hash đánh dấu 「lệnh nguồn」là giao dịch của người khác kích hoạt; 「giao dịch」mới là lệnh bạn gửi; nhấp hash xem được trên trình duyệt khối.
* Bỏ qua có hai kiểu: không trong danh sách trắng, trúng địa chỉ loại trừ, chưa bật hướng tương ứng — gộp một dòng 「lọc gần 1 phút」kèm số lệnh; vượt khoảng tiền, thiếu số dư ví, thiếu dự phòng Gas — ghi ngay một dòng bỏ qua. 「Ẩn dòng đã bỏ qua」để ẩn.
* Phí 5% chỉ là một khoản; còn phí pool (V2 khoảng 0.25%–0.3%, V3 theo mức chọn), trượt giá và Gas. Copy trade chuyển lệnh người khác theo luật, không bảo đảm theo là có lời.
* Danh sách trắng để trống thì mọi lệnh mua trong khoảng tiền đều kích hoạt; nên điền một hai địa chỉ, tỷ lệ khoảng 10%, chạy một lệnh nhỏ rồi tăng.
* Copy ngược cũng là đặt tiền thật: người mua bạn bán, trong xu hướng tăng một chiều là short ngược, thử lượng nhỏ trước.
* Đổi chuỗi trên thanh đầu trang sẽ dừng copy ngay (đang theo pool chuỗi cũ); đổi token hoặc mức phí phải xác nhận lại 「pool theo dõi」.
* Khóa riêng ví thực thi chỉ ký trong trình duyệt máy, copy trade không lưu hay tải thêm; bộ ví dùng chung với bot vốn hóa.

## Câu hỏi thường gặp

### Q: Copy trade có dùng khóa riêng không?

**A:** Ví thực thi tạo hoặc nhập trong bảng bot vốn hóa, ký trên trình duyệt máy; copy trade không lưu hay tải thêm khóa riêng.

### Q: Hỗ trợ những chuỗi nào?

**A:** BNB Chain, testnet BSC, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, Arc. Chuỗi khác báo 「chưa hỗ trợ copy trade: chưa cấu hình sàn V2/V3 để theo」.

### Q: Danh sách trắng để trống được không?

**A:** Được, nhưng tức là theo mọi lệnh trong pool, mọi lệnh mua trong khoảng tiền đều kích hoạt. Muốn chỉ theo người cụ thể thì mỗi dòng một địa chỉ.

### Q: Vì sao có lệnh không theo kịp?

**A:** Khoảng tiền, danh sách trắng, địa chỉ loại trừ, hướng đều lọc trước; khớp rồi vẫn có thể bỏ qua vì thiếu số dư, thiếu dự phòng Gas, node trễ. Nhật ký ghi lý do; lý do thuộc nhóm không theo sẽ gộp đếm.

### Q: Phí tính thế nào?

**A:** Mỗi lệnh 5% giá trị khớp, đơn vị coin định giá. Ví dụ pool coin gốc, tỷ lệ 100% theo lệnh mua 1 BNB: lệnh này tiêu 1 BNB, thêm 0.05 BNB phí (Gas riêng); lệnh bán trừ 5% từ tiền thu được.

### Q: Copy trade và bot vốn hóa quan hệ thế nào?

**A:** Dùng chung bộ ví thực thi và danh sách node, nhưng copy trade là trang độc lập /bot/follow, theo lệnh thật trong pool chứ không tạo khối lượng theo khoảng cách; đổi chuỗi thì copy dừng.

### Q: Copy ngược là gì?

**A:** Đảo hướng: nguồn mua bạn bán, nguồn bán bạn mua. Phù hợp hedge hoặc bắt hồi, nhưng cũng là đặt lệnh thật và cũng lỗ được; thử lượng nhỏ.
