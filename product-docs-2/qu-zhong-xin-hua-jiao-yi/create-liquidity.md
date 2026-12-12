---
description: "Thêm hoặc rút thanh khoản V2 trên GTokenTool; chưa có pool thì tạo theo tỷ lệ nạp."
---

# Thêm / rút thanh khoản V2

Công cụ thêm pool V2 của GTokenTool gom “tạo pool”và “rút pool”vào cùng một trang: nhập địa chỉ token của nền tảng là tự đọc coin bể gốc và route, điền số lượng hai bên là thêm pool được; sau đó cũng rút LP trên trang này. Chưa có pool thì thêm pool sẽ tạo cặp giao dịch theo tỷ lệ bạn nạp.

## Video hướng dẫn

{% embed url="https://youtu.be/eJKsIdWNktY" %}

## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), có coin gốc trả phí nền tảng và Gas.
2. Địa chỉ hợp đồng token đã phát hành.
3. Coin bể gốc: ưu tiên USDT, USDC, WBNB… là token chuẩn không thuế.
4. Số lượng hai token. Pool V2 định giá theo tỷ lệ; lần đầu thêm pool, tỷ lệ hai token chính là giá khởi điểm.
5. Phí nền tảng (lấy theo hiển thị trên trang): BSC thêm pool 0.01 BNB; rút pool không thu phí nền tảng, chỉ trả Gas.

{% hint style="warning" %}
Token có thuế chuyển khoản, callback, chia thưởng hoặc giới hạn nắm giữ mỗi địa chỉ có thể khiến thêm pool, hoàn tiền hoặc chia thưởng thất bại. Coin bể gốc đừng chọn loại token này; nếu token của nền tảng có cơ chế, hãy thử với lượng nhỏ trước.
{% endhint %}

## Các bước thao tác

### 1. Mở trang và kết nối ví

Mở: [https://www.gtokentool.com/addliquidity?chainId=56](https://www.gtokentool.com/addliquidity?chainId=56)

Kết nối ví ở góc phải trên và xác nhận mạng đúng chuỗi muốn thêm pool. Đầu trang có hai tab “Thêm thanh khoản”và “Rút thanh khoản”.

### 2. Điền địa chỉ token và đọc bể gốc / route

Dán địa chỉ ERC-20 của bạn vào “Địa chỉ token”, nhấp `Đọc bể gốc / route`.

* Token chuẩn do nền tảng tạo nếu có ghi coin bể gốc sẽ tự điền coin bể gốc và route.
* Không có ghi coin bể gốc thì trang nhắc bạn tự chọn coin bể gốc và route.
* Đã có cặp giao dịch sẽ hiển thị địa chỉ cặp; chưa có thì khi thêm pool sẽ tạo theo tỷ lệ.

<figure><img src="../.gitbook/assets/en-evm-addliquidity-form.png" alt=""><figcaption><p>Thêm thanh khoản V2: địa chỉ token, route, số lượng hai bên và phí nền tảng</p></figcaption></figure>

### 3. Chọn coin bể gốc, điền số lượng và trượt giá

* **Địa chỉ coin bể gốc**: chọn coin thường dùng trong danh sách hoặc điền trực tiếp địa chỉ hợp đồng ERC-20.
* **Số lượng token / Số lượng coin bể gốc**: điền số lượng hai bên muốn nạp. Đã có pool thì đổi một bên sẽ tự tính bên kia theo tỷ lệ dự trữ on-chain.
* **Trượt giá (%)**: để trống hoặc 0 là không đặt mức tối thiểu; thường điền 1.

Trang hiển thị giá hiện tại và LP dự kiến nhận.

### 4. Approve và thêm thanh khoản

Lần đầu thêm pool cho một ERC-20 cần approve trước; bên coin gốc không cần approve, trả luôn theo giao dịch thêm pool. Approve xong nhấp `Thêm thanh khoản`, xác nhận giao dịch trong ví. Thành công thì LP vào ví bạn.

### 5. Rút thanh khoản (tùy chọn)

Chuyển sang tab “Rút thanh khoản”:

1. Điền địa chỉ LP (cặp giao dịch), nhấp `Đọc pool`; trang đọc ra hai coin, số dư LP của bạn và lượng nhận theo tỷ lệ.
2. Điền số lượng LP muốn rút; nhấp `Tất cả` để rút hết.
3. Lần đầu rút cần approve LP, sau đó nhấp `Rút thanh khoản` và xác nhận trong ví.

Bên coin gốc sẽ được route đổi thành BNB trả lại cho bạn.

<figure><img src="../.gitbook/assets/en-evm-removeliquidity-form.png" alt=""><figcaption><p>Rút thanh khoản V2: đọc LP rồi lấy lại hai bên theo tỷ lệ</p></figcaption></figure>

## Kết quả và lưu ý

* Thêm pool thành công, bạn nhận token LP đại diện phần của mình trong pool; rút pool sẽ đốt LP và lấy lại hai token theo tỷ lệ hiện tại.
* Pool chưa tồn tại thì thêm pool sẽ tạo cặp giao dịch; tỷ lệ nạp lần đầu quyết định giá khởi điểm, kiểm tra lại trước khi gửi.
* Phí nền tảng thêm pool trên BSC là 0.01 BNB; chuỗi khác theo hiển thị trên trang; rút pool không thu phí nền tảng.
* Lượng nhận khi rút thay đổi theo giá và phí pool; giá trị gần như không đổi, có thể có tổn thất tạm thời.
* Mỗi bước đều mất Gas; token có thuế hoặc chia thưởng thì trước hết xác nhận coin bể gốc là token chuẩn, tránh thêm pool thất bại hoặc chia thưởng bất thường.

## Câu hỏi thường gặp

### Q: Thêm pool cần chuẩn bị bao nhiêu hai token?

**A:** Đã có pool thì hai bên khớp theo tỷ lệ dự trữ on-chain; pool mới thì tạo theo tỷ lệ bạn điền. Trang sẽ gợi ý số lượng mong đợi, điền theo tính toán trên trang.

### Q: Thêm pool xong rút ngay được không?

**A:** Được; rút pool không mất phí nền tảng, chỉ trả Gas. Nhận lại hai token theo tỷ lệ hiện tại, số lượng có thể khác lúc nạp.

### Q: Vì sao khuyến nghị coin bể gốc USDT, USDC, WBNB?

**A:** Đây là token chuẩn không thuế, thêm pool và hoán đổi sau này ổn định nhất. Token có thuế chuyển khoản, callback hoặc giới hạn mỗi địa chỉ có thể làm thêm pool, hoàn tiền hoặc chia thưởng thất bại.

### Q: Thêm pool xong token có giá tự động không?

**A:** Có. Pool V2 định giá theo tỷ lệ dự trữ hai token; tỷ lệ lần thêm đầu là giá mở bán. Pool càng sâu, trượt giá càng nhỏ.

### Q: Phí nền tảng và Gas có phải một khoản không?

**A:** Không. Phí nền tảng là phí dịch vụ thêm pool GTokenTool thu; Gas là phí đóng gói giao dịch on-chain; cần chuẩn bị cả hai.

