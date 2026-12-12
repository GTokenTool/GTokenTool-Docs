---
hidden: true
---

# 📤 Tự động bán Solana

## Chuẩn bị

1. Một máy tính hoặc một điện thoại
2. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation))
3. Private key của các ví sẽ giao dịch hàng loạt
4. Token cần cho giao dịch hàng loạt
5. Một ít SOL để trả phí giao dịch

## Lưu ý

1. Bot chạy chế độ `một tuyến`: nghĩa là pool của SOL chỉ giao dịch được bằng SOL.
2. Bot hỗ trợ mọi loại pool.
3. Dự án vừa mở bán thường có giá chưa ổn định, hay phải `tăng trượt giá` mới khớp lệnh.
4. Phần lớn lý do giao dịch thất bại là mấy trường hợp sau: không đủ số dư (xem lại tham số đã điền sai chưa), giao dịch hết hạn (node chậm), không làm đúng quy trình (ví dụ chưa tra pool đã vào giao dịch), phí mạng quá thấp (có thể tăng phí mạng).
5. Private key của bạn không được lưu trên nền tảng, mọi thao tác đều chạy ở phía frontend, cứ yên tâm dùng. Nếu vẫn lo, có thể dùng ví mới để thao tác.

## Quy trình tự động bán Solana

### 1. Kết nối ví

Vào trang tự động bán Solana: [https://sol.gtokentool.com/zh-CN/market/AutoSell](https://sol.gtokentool.com/zh-CN/market/AutoSell), nhấp kết nối ví ở góc phải trên và chọn mạng Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. Nhập token cần giao dịch hàng loạt

Nhập hợp đồng token để tìm token rồi chọn token mục tiêu.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

Sau đó chọn token cơ sở tương ứng.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. Xem id pool giao dịch

Chọn token xong, cuộn xuống nhật ký ở cuối màn hình để xem id pool hiện tại và giá hiện tại. Nhấp `Xóa nhật ký`để xóa thông tin nhật ký; xóa xong mà muốn xác nhận lại id pool thì nhấp nút `Tra pool`.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. Cài các tham số liên quan

**Chế độ giao dịch:** mua trước rồi bán; chỉ bán không mua.

**Số tiền:** có bốn cách chọn.

* Tất cả: mua hết token trong một lần, không quan tâm giá và trượt giá.
* Ngẫu nhiên: mua ngẫu nhiên theo khoảng tiền đã đặt.
* Cố định: mua theo số SOL cố định.
* Phần trăm ngẫu nhiên: mua ngẫu nhiên theo khoảng phần trăm đã đặt.

**Số lượng bán (%):** phần trăm số tiền bán ra.

**Biến động giá (%):** đặt mức giá khi bán. <mark style="color:purple;">Mua trước rồi bán</mark>: nếu biến động giá là 2%, mua ở giá 100 thì sẽ bán ở giá 102. <mark style="color:purple;">Chỉ bán không mua</mark>: nếu biến động giá là 2%, giá hiện tại là 100 thì giá bán sẽ là 102, mọi ví sẽ bán ở mức 102. <mark style="color:purple;">Nếu trong thời gian bán đã đặt mà giá chưa đạt mức này, lệnh sẽ bán theo giá tại thời điểm hết thời gian bán.</mark>

**Thời gian bán:** khoảng cách từ mỗi lần mua đến lúc thực hiện bán, tính bằng giây.

**Khoảng cách thực hiện:** khoảng cách thực hiện giữa các ví, tính bằng giây.

**Trượt giá:** mức hao hụt tối đa có thể chấp nhận cho mỗi giao dịch. Với token vừa mở bán, nên để trượt giá cao hơn một chút.

**RPC:** node mặc định là node công cộng, tốc độ giao dịch khá chậm; cần nhanh hơn thì điền node RPC của riêng bạn.

**PUMP không tra được pool**: bật tùy chọn này khi PUMP không tra được pool.

**Tự chọn DEX**: khi đã rõ DEX thì tự chọn DEX thủ công. Khi chưa rõ DEX thì bật tùy chọn này. <mark style="color:purple;">Nếu chọn DEX thủ công mà giao dịch không thành công, hãy chuyển sang tự chọn DEX rồi giao dịch lại.</mark>

**Gas:** phần nào quyết định tốc độ giao dịch, phí mạng càng cao thì về nguyên tắc giao dịch càng nhanh.

* Mặc định: trả thêm 500000 gas, khoảng 0.000175 SOL.
* Nhanh: trả thêm 1000000 gas, khoảng 0.00035 SOL.
* Khác: tự nhập mức gas tùy chỉnh.

{% hint style="warning" %}
Nếu node của chúng tôi không đáp ứng yêu cầu luồng của bạn, hãy mua node riêng.

Nếu bạn nhấp “Dừng”mà luồng chưa dừng, hãy nhấp thêm vài lần để dừng. Nếu bạn chọn bán tất cả, luồng sẽ tự dừng.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. Import ví hàng loạt, cài tham số

Import ví hàng loạt, tra số dư ví; nhấp `Làm mới ví`để cập nhật số dư, nhấp nút `Xóa`để xóa ví, nhấp bán để bán riêng từng ví. Điền `Biến động giá`và `Thời gian bán`. <mark style="color:purple;">Nếu đã cài ở phần trên thì có thể bỏ qua, khi đó mọi ví dùng chung tham số phía trên; cũng có thể cài riêng tham số cho từng ví.</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. Bắt đầu giao dịch hàng loạt

Có thể xem nhật ký giao dịch theo thời gian thực.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

[_**GTokenTool | Bộ công cụ Solana: tạo token, airdrop hàng loạt, bot tạo lập thị trường và nhiều hơn nữa**_](https://sol.gtokentool.com)

**An toàn, mã nguồn mở, mang trải nghiệm một điểm đến tiện lợi nhất cho người dùng Solana.**

GTokenTool cộng đồng:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter:  [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">bảo lưu quyền sửa đổi, thay đổi hoặc hủy bỏ thông báo này bất cứ lúc nào theo toàn quyền quyết định của mình vì bất kỳ lý do gì, không cần thông báo trước. Thông tin trên chỉ mang tính tham khảo; GTokenTool không đưa ra bất kỳ khuyến nghị hay bảo đảm nào về bất kỳ tài sản ảo, sản phẩm hoặc hoạt động khuyến mại nào trên nền tảng. Giá tài sản ảo biến động rất mạnh, đầu tư và giao dịch tài sản ảo có rủi ro rất lớn. Hãy đầu tư thận trọng.</mark>_
