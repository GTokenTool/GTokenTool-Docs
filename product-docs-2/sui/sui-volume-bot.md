---
description: "Bot quản lý vốn hóa chuỗi Sui: ví hàng loạt tự động mua bán, tạo khối lượng, đẩy giá."
---

# Hướng dẫn bot quản lý vốn hóa chuỗi Sui

Bot vốn hóa Sui của GTokenTool dùng ví hàng loạt để tự động mua, bán hoặc tạo khối lượng giao dịch theo khoảng thời gian đặt trước, hỗ trợ ba chế độ: đẩy giá, xả giá và tạo khối lượng. Chỉ cần nhập ví, chọn đồng cơ sở và đồng mục tiêu, đặt tham số rồi khởi động.

Phí dịch vụ nền tảng là **0.02 SUI** mỗi giao dịch on-chain, Gas on-chain trả riêng.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Một máy tính hoặc một điện thoại.
2. Cài ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
3. Private key của các ví cần giao dịch hàng loạt.
4. Token cần cho việc giao dịch hàng loạt.
5. Trong ví có đủ SUI và token của pool cơ sở; thiếu sẽ khiến giao dịch thất bại.

## Các bước thao tác

### 1. Mở bot vốn hóa và kết nối ví

Bot vốn hóa: [https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

Vào trang, kiểm tra ở góc phải trên xem mạng đang là “Mainnet”, nhấp “Kết nối ví”, nên dùng Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Kết nối ví ở góc phải trên"><figcaption><p>Kiểm tra Mainnet ở góc phải trên rồi nhấp “Kết nối ví”</p></figcaption></figure>

### 2. Chọn cặp token

<figure><img src="../.gitbook/assets/en-sui3-volume-pair.png" alt="Cặp token"><figcaption><p>Cặp token: đồng cơ sở và đồng mục tiêu</p></figcaption></figure>

**Đồng cơ sở (đồng định giá):** nhấp vào khu đồng cơ sở, chọn SUI, USDC hoặc USDT trong cửa sổ hiện ra:

<figure><img src="../.gitbook/assets/en-sui3-volume-base-token.png" alt="Chọn đồng cơ sở"><figcaption><p>Đồng cơ sở: SUI / USDC / USDT</p></figcaption></figure>

**Đồng mục tiêu:** nhấp vào khu đồng mục tiêu, nhập kiểu token Sui đầy đủ trong cửa sổ (định dạng `0x…::module::SYMBOL`, ví dụ `0x0eab…369c::echo::ECHO`) rồi tìm và chọn. Phải kết nối ví trước mới tìm được token on-chain.

<figure><img src="../.gitbook/assets/en-sui3-volume-target-token.png" alt="Chọn đồng mục tiêu"><figcaption><p>Đồng mục tiêu: nhập kiểu token đầy đủ rồi tìm</p></figcaption></figure>

### 3. Chọn chế độ và đặt tham số

* **Mua (đẩy giá):** giá mục tiêu phải cao hơn giá hiện tại; số tiền là lượng SUI sẽ chi.
* **Bán (xả giá):** giá mục tiêu phải thấp hơn giá hiện tại; số tiền là lượng token sẽ bán.
* **Tạo khối lượng:** mua và bán ngẫu nhiên, có thể đặt xác suất mua/bán, số tiền và ngưỡng tối thiểu.

<figure><img src="../.gitbook/assets/en-sui3-volume-sell-mode.png" alt="Tham số chế độ bán"><figcaption><p>Tham số chế độ bán (xả giá)</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-volume-wash-mode.png" alt="Tham số chế độ tạo khối lượng"><figcaption><p>Tham số chế độ tạo khối lượng</p></figcaption></figure>

Giải thích tham số thực thi:

* **Khoảng thực thi:** số giây giữa hai lần mua hoặc bán.
* **Trượt giá:** mức hao hụt tối đa chấp nhận cho mỗi giao dịch; token mới lên sàn nên tăng vừa phải.
* **Chọn DEX:** chọn đúng loại pool, nếu không giao dịch có thể thất bại.
* **GAS:** mặc định khoảng 0.01 SUI, nhanh khoảng 0.02 SUI, cũng có thể tự đặt.
* **Cài đặt nâng cao:** đa luồng (các ví tranh nhau, có thể thất bại một ít), hạn mức mua tối đa, số vòng tạo giao dịch…, mở ra khi cần.

### 4. Nhập ví cho bot

Nhấp tab “Ví bot”ở bên phải (hoặc “Quản lý ví”), rồi nhấp “Nhập ví”:

* Nhập private key của ví có sẵn, hoặc tạo hàng loạt ví mới;
* Nhập xong có thể “Làm mới ví”để cập nhật số dư, “Xóa tất cả”để dọn sạch;
* Chỉ những ví được tích mới tham gia giao dịch.

<figure><img src="../.gitbook/assets/en-sui3-volume-bot-wallets.png" alt="Ví bot"><figcaption><p>Ví bot: nhập ví và tích chọn ví tham gia giao dịch</p></figcaption></figure>

### 5. Bắt đầu chạy

Quay lại tab “Bot vốn hóa”, tích chọn ví rồi nhấp “Bắt đầu”, nhật ký chạy hiển thị theo thời gian thực; cần dừng thì nhấp “Dừng”. Mỗi lần chạy lưu lại một bản ghi.

<figure><img src="../.gitbook/assets/en-sui3-volume-run-log.png" alt="Nhật ký chạy"><figcaption><p>Nhật ký chạy: bắt đầu / dừng, log và giá hiện tại</p></figcaption></figure>

## Kết quả và lưu ý

* Log báo thành công và tra được giao dịch tương ứng trên Suiscan nghĩa là giao dịch đó đã lên chuỗi.
* Trượt giá, giá mục tiêu, Gas và đa luồng đều ảnh hưởng đến tỷ lệ thành công; token mới lên sàn nên thử với số lượng nhỏ trước.
* Private key chỉ được ký ở phía người dùng, nền tảng không lưu; dùng xong nên đổi ví kịp thời.
* Phí dịch vụ là **0.02 SUI / lệnh**, Gas on-chain trả riêng, lấy theo hiển thị trên trang.
* Chuyển sang tab trình duyệt khác, thu nhỏ cửa sổ, để máy ngủ hoặc khóa màn hình có thể làm chậm thực thi; đóng trang sẽ dừng các giao dịch tiếp theo.

## Câu hỏi thường gặp

### Q: Vì sao không tìm được đồng mục tiêu?

**A:** Cần nhập kiểu token Sui đầy đủ (`0x…::module::SYMBOL`), không chỉ địa chỉ; đồng thời phải kết nối ví trước mới tìm được.

### Q: Vì sao giao dịch cứ thất bại?

**A:** Thường là do trượt giá quá thấp, thiếu Gas, chọn sai pool DEX hoặc ví không đủ số dư; tăng trượt giá và Gas vừa phải rồi thử lại.

### Q: Private key có an toàn không?

**A:** Private key chỉ tham gia ký ở máy bạn, nền tảng không tải lên; vẫn nên dùng ví phụ số dư nhỏ và đổi ví kịp thời sau khi xong việc.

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
