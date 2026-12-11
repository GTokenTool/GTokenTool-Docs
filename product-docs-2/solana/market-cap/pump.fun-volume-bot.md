---
description: Các bước đầy đủ của bot quản lý vốn hóa Pump.fun
hidden: true
---

# Bot vốn hóa Pump.fun

Bot vốn hóa Pump fun là hệ bot hỗ trợ giao dịch tự động và giao dịch hàng loạt trong nội bộ pump.fun, cho phép mua bán theo giá mục tiêu đã đặt. Quản lý nhiều tài khoản, thực thi giao dịch hàng loạt hiệu quả, giảm chi phí và thời gian, tối ưu hiệu quả sử dụng vốn.

## Video hướng dẫn

{% embed url="https://youtu.be/wwexq1wDYP0" %}

Dùng công cụ giao dịch hàng loạt của bot vốn hóa Pump fun để quản lý nhiều tài khoản dễ dàng, thực thi giao dịch hàng loạt hiệu quả, giảm chi phí và thời gian, tối ưu hiệu quả sử dụng vốn.

## Chuẩn bị

1. Một máy tính hoặc một điện thoại
2. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation))
3. Private key của các ví sẽ giao dịch hàng loạt
4. Token cần cho giao dịch hàng loạt
5. Một ít SOL để trả phí giao dịch

## Lưu ý

1. Bot chạy chế độ `một tuyến`: nghĩa là pool của SOL chỉ giao dịch được bằng SOL.
2. Bot hiện hỗ trợ pool của pump.
3. Dự án vừa mở bán thường có giá chưa ổn định, hay phải `tăng trượt giá` mới khớp lệnh
4. Phần lớn lý do giao dịch thất bại là mấy trường hợp sau: không đủ số dư (xem lại tham số đã điền sai chưa), giao dịch hết hạn (node chậm), không làm đúng quy trình (ví dụ chưa tra pool đã vào giao dịch), phí mạng quá thấp (có thể tăng phí mạng).
5. Private key của bạn không được lưu trên nền tảng, mọi thao tác đều chạy ở phía frontend, cứ yên tâm dùng. Nếu vẫn lo, có thể dùng ví mới để thao tác.

## Hướng dẫn bot vốn hóa Pump.fun

### 1. Kết nối ví

Vào trang bot vốn hóa Pump.fun: [https://sol.gtokentool.com/zh-CN/market/pumpMarket](https://sol.gtokentool.com/zh-CN/market/pumpMarket), nhấp kết nối ví ở góc phải trên và chọn mạng Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-33-41.png" alt=""><figcaption></figcaption></figure>

### 2. Nhập token cần giao dịch hàng loạt

Nhập hợp đồng token để tìm token và chọn token mục tiêu.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-36-33.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-03.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-13.png" alt=""><figcaption></figcaption></figure>

### 3. Xem giá hiện tại của token trong pool

Chọn token xong, cuộn xuống nhật ký ở cuối màn hình để xem giá hiện tại của token trong pool. Nhấp `Xóa nhật ký`để xóa thông tin nhật ký; xóa xong mà muốn xác nhận lại giá hiện tại của token trong pool thì nhấp nút `Tra pool`.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-38-28.png" alt=""><figcaption></figcaption></figure>

### 4. Import ví hàng loạt

Import ví hàng loạt, tra số dư ví; nhấp `Làm mới ví`để cập nhật số dư. Nhấp `Xóa tất cả`để xóa toàn bộ ví. Tick ví rồi nhấp `Bán tất cả`để bán ngay toàn bộ token mục tiêu trong các ví đã chọn. Nhấp nút `Xóa`để xóa riêng từng ví. Nhấp `Bán`để bán toàn bộ token mục tiêu trong ví tương ứng. Nhấp biểu tượng làm mới cạnh token mục tiêu để cập nhật số dư token mục tiêu trong ví.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-39-42.png" alt=""><figcaption></figcaption></figure>

### 5. Cài các tham số liên quan

**Chế độ giao dịch:** đẩy giá → mua token; xả hàng → bán token; bơm khối lượng giao dịch → mua bán ngẫu nhiên.

**Giá mục tiêu:** ở chế độ đẩy giá, <mark style="color:purple;">giá mục tiêu phải cao hơn giá token hiện tại</mark>. Ở chế độ xả hàng, <mark style="color:purple;">giá mục tiêu phải thấp hơn giá token hiện tại</mark>.

**Số tiền:** ở chế độ đẩy giá, số tiền này là lượng SOL bạn chi ra. Ở chế độ xả hàng, số tiền này là lượng token bạn bán.

* **Tất cả:** bán hết token trong một lần, không quan tâm giá và trượt giá.
* **Ngẫu nhiên:** mua/bán token ngẫu nhiên theo khoảng tiền đã đặt.
* **Cố định:** mua theo số SOL cố định, hoặc bán theo số lượng token cố định.

**Xác suất mua (%):** ở chế độ bơm khối lượng giao dịch, xác suất thực hiện lệnh mua token.

**Xác suất bán (%):** ở chế độ bơm khối lượng giao dịch, xác suất thực hiện lệnh bán token.

**Số tiền mua:** khoảng tiền dùng để mua token.

**Phần trăm số tiền bán (%):** phần trăm token bán ra.

**Ngưỡng tối thiểu token bán:** khi token mục tiêu còn lại đến mức này thì chỉ mua, không bán nữa.

**Khoảng cách thực hiện:** khoảng cách giữa mỗi lần mua hoặc bán, tính bằng giây.

**Trượt giá:** mức hao hụt tối đa có thể chấp nhận cho mỗi giao dịch. Với token vừa mở bán, nên để trượt giá cao hơn một chút.

**Gas:** phần nào quyết định tốc độ giao dịch, phí mạng càng cao thì về nguyên tắc giao dịch càng nhanh.

* Mặc định: trả thêm 500000 gas, khoảng 0.000175 SOL.
* Nhanh: trả thêm 1000000 gas, khoảng 0.00035 SOL.
* Khác: tự nhập mức gas tùy chỉnh.

**Số vòng đặt lệnh:** đặt số lần giao dịch. <mark style="color:purple;">Nếu đặt mục này, bot sẽ tự dừng giao dịch khi đủ số lần, không cần dừng tay.</mark> Mỗi ví chạy một lượt tính là một vòng.

**Đa luồng:** bật đa luồng thì các ví cạnh tranh nhau, ví mới giao dịch thất bại là bình thường, chạy hết một vòng là ổn.

{% hint style="warning" %}
Nếu node của chúng tôi không đáp ứng yêu cầu luồng của bạn, hãy mua node riêng.

Nếu nhấp dừng mà luồng chưa dừng, hãy nhấp dừng vài lần; chọn xả hàng tất cả sẽ tự dừng.
{% endhint %}

**Tham số chế độ đẩy giá:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-41-57.png" alt=""><figcaption></figcaption></figure>

**Tham số chế độ xả hàng:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-49-31.png" alt=""><figcaption></figcaption></figure>

**Tham số chế độ bơm khối lượng giao dịch:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-51-18.png" alt=""><figcaption></figcaption></figure>

### 6. Bắt đầu giao dịch hàng loạt

Tick ví rồi nhấp `Bắt đầu`là có thể giao dịch. Có thể xem nhật ký giao dịch theo thời gian thực. Giao dịch xong, có thể nhấp `Xem hash`trong nhật ký, sao chép hash rồi vào [trình duyệt khối](https://solscan.io/) để xem bản ghi giao dịch, hoặc nhấp biểu tượng làm mới cạnh token mục tiêu để xem giao dịch có thành công không.

**Ví dụ với chế độ đẩy giá:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-47-29.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-17-53.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Lưu ý**: bot này chủ yếu giao dịch coin nội bộ PUMP; nếu token đã được phát hành lên Raydium, hãy dùng bot khác và chọn Raydium AMM.
{% endhint %}

## Câu hỏi thường gặp

### Q: Sao không tra được pool của tôi?

**A:** Hiện bot chưa hỗ trợ token Token2022, loại token này có thể không tra được pool.

### Q: Import nhiều địa chỉ để chạy volume chống kẹp thì số lần tính theo từng địa chỉ hay tổng?

**A:** Số lần là tổng của tất cả địa chỉ. Mỗi địa chỉ mua + bán một lệnh tính là một lần. Các ví lần lượt chạy volume cho đến khi đủ tổng số lần đã đặt.

### Q: Bot này có dùng để bắt đáy coin rác không?

**A:** Bot quản lý vốn hóa dành cho dự án kiểm soát giá, không phải để đánh nhanh coin rác khi mở bán. Tuy vẫn dùng để giao dịch được, nhưng nó không mua bán nhanh như các PEPE BOT trên thị trường, hiện chưa có tính năng đó.

### Q: Import được tối đa bao nhiêu ví?

**A:** Để đảm bảo ổn định và mượt mà, nên import ít hơn 100 ví mỗi lần.

### Q: Nền tảng có lấy được private key của tôi không?

**A:** Tuyệt đối không, private key của bạn không được lưu trên nền tảng, mọi thao tác đều chạy ở phía frontend, cứ yên tâm dùng. Nếu vẫn lo, có thể dùng ví mới để thao tác.

[_**GTokenTool | Bộ công cụ Solana: tạo token, airdrop hàng loạt, bot tạo lập thị trường và nhiều hơn nữa**_](https://sol.gtokentool.com)

**An toàn, mã nguồn mở, mang trải nghiệm một điểm đến tiện lợi nhất cho người dùng Solana.**

GTokenTool cộng đồng:

Telegram：[**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter: [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook：[**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github：[**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube：[**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">bảo lưu quyền sửa đổi, thay đổi hoặc hủy bỏ thông báo này bất cứ lúc nào theo toàn quyền quyết định của mình vì bất kỳ lý do gì, không cần thông báo trước. Thông tin trên chỉ mang tính tham khảo; GTokenTool không đưa ra bất kỳ khuyến nghị hay bảo đảm nào về bất kỳ tài sản ảo, sản phẩm hoặc hoạt động khuyến mại nào trên nền tảng. Giá tài sản ảo biến động rất mạnh, đầu tư và giao dịch tài sản ảo có rủi ro rất lớn. Hãy đầu tư thận trọng.</mark>_
