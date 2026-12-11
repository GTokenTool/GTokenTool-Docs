---
description: "Dùng một token để tạo pool cặp stablecoin trên PancakeSwap V3: chọn coin bể gốc, nhập giá và số lượng, hoàn tất on-chain một bước."
---

# Tạo pool ổn định V3

Pool ổn định V3 của GTokenTool chỉ nạp token dự án, đặt thanh khoản theo giá bạn nhập vào một bên dải hẹp của cặp 「token dự án × stablecoin」. Tương thích PancakeSwap V3, mức phí cố định 0.01%, phù hợp stablecoin và tài sản ít biến động.

Pool ổn định chỉ hỗ trợ **token chuẩn**; token có thuế hoặc cơ chế khác hãy thêm pool V2.

## Chuẩn bị

1. Một máy tính hoặc điện thoại.
2. Ví BSC ([Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Địa chỉ token dự án muốn tạo pool, phải là token chuẩn (không thuế/không cơ chế chuyển khoản).
4. Trong ví chuẩn bị: token dự án + 0.02 BNB phí + Gas.
5. Coin bể gốc: stablecoin như USDT / USDC / DAI, theo danh sách trên trang.

## Các bước thao tác

### 1. Kết nối ví và xác nhận mạng

Vào [https://www.gtokentool.com/stableSwap?chainId=56](https://www.gtokentool.com/stableSwap?chainId=56), nhấp 「Kết nối ví」ở góc phải trên, chọn ví trình duyệt (Injected / MetaMask) và chuyển sang **BNB Chain**.

Kết nối thành công, góc phải trên hiển thị địa chỉ ví.

<figure><img src="../.gitbook/assets/en-bz-stable-page.png" alt=""><figcaption><p>Trang tạo pool ổn định V3</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-stable-connect-modal.png" alt=""><figcaption><p>Kết nối ví: chọn ví trình duyệt và chuyển sang BNB Chain</p></figcaption></figure>

### 2. Chọn coin bể gốc

「Chọn sàn」cố định là **PancakeSwap V3**; trong 「Chọn coin bể gốc」chọn USDT, USDC hoặc DAI (theo danh sách trên trang).

Coin bể gốc là stablecoin phía bên kia pool; giá điền sau đó tính theo coin này.

<figure><img src="../.gitbook/assets/en-bz-stable-base-asset.png" alt=""><figcaption><p>Chọn sàn và coin bể gốc</p></figcaption></figure>

### 3. Nhập địa chỉ token dự án

Điền địa chỉ hợp đồng token dự án vào 「Địa chỉ token」. Đọc được hợp đồng thì bên dưới hiển thị 「Ký hiệu · độ chính xác」và số dư ví.

{% hint style="info" %}
Pool ổn định chỉ hỗ trợ token chuẩn. Token có thuế, trừ phí chuyển khoản hoặc cơ chế khác hãy tạo pool thanh khoản V2, không dùng pool ổn định.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-stable-token-address.png" alt=""><figcaption><p>Nhập địa chỉ token dự án, xác nhận ký hiệu, độ chính xác và số dư</p></figcaption></figure>

### 4. Điền giá giao dịch và số lượng thêm pool

* **Giá giao dịch**: `1 token dự án = ? coin bể gốc`. Ví dụ điền 1 nghĩa là 1 token dự án = 1 USDT.
* **Số lượng thêm pool**: lượng token dự án đưa vào pool; nhấp 「Tất cả」sẽ điền theo số dư hiện tại.

Trang đặt thanh khoản chỉ ở phía token dự án theo mức phí 0.01%: token dự án là token0 thì dải mở trên giá hiện tại, là token1 thì mở dưới giá hiện tại. Trước khi điền giá, xác nhận thứ tự token dự án và coin bể gốc để tránh mở ngược dải.

<figure><img src="../.gitbook/assets/en-bz-stable-full-card.png" alt=""><figcaption><p>Chọn coin bể gốc, điền địa chỉ token, giá và số lượng</p></figcaption></figure>

### 5. Nhấp 「Thêm pool ngay」

Xác nhận 「Phí: 0.02 BNB」và số lượng, rồi nhấp 「Thêm pool ngay」.

Lần đầu dùng token này cần approve cho route tạo pool; ví sẽ hiện hai lần xác nhận: **approve** và **tạo pool**. Thành công thì trang hiển thị 「Tạo pool thành công」và mã giao dịch.

<figure><img src="../.gitbook/assets/en-bz-stable-pool-created.png" alt=""><figcaption><p>Tạo pool thành công: hiển thị mã giao dịch</p></figcaption></figure>

## Kết quả và lưu ý

* Tạo pool thành công, bạn nhận vị thế V3 với giá nằm trong dải hẹp đã đặt; thứ tự token dự án và stablecoin quyết định hướng dải.
* Pool ổn định chỉ hỗ trợ token chuẩn; token có thuế hoặc cơ chế khác hãy dùng V2, đừng cố tạo pool ổn định.
* Điền sai giá sẽ mở dải về phía bên kia giá hiện tại, phải rút pool làm lại; kiểm tra hướng và số lượng trước khi gửi.
* Mức phí cố định 0.01%; giá ra khỏi dải thì ngừng kiếm phí, chỉ phù hợp tài sản ít biến động.
* Phí nền tảng 0.02 BNB, thêm Gas approve và tạo pool; dòng 「Phí」trên trang hiển thị chi phí hiện tại.

## Câu hỏi thường gặp

### Q: Pool ổn định V3 một token là gì?

**A:** Pool thanh khoản tập trung của PancakeSwap V3, có thể chỉ nạp phía token dự án, tập trung thanh khoản vào dải giá hẹp của cặp stablecoin. Hiệu quả vốn cao hơn V2, trượt giá thấp hơn.

### Q: Chỉ dùng cho stablecoin à?

**A:** Pool ổn định phù hợp cặp tài sản neo giá gần 1:1; token biến động mạnh phù hợp V2 hoặc pool dải giá V3 thông thường.

### Q: Tạo pool cần hai coin không?

**A:** Không. Trang chỉ yêu cầu nạp token dự án, coin bể gốc chỉ dùng để định giá và ghép cặp.

### Q: Token có thuế tạo được pool ổn định không?

**A:** Không. Pool ổn định chỉ hỗ trợ token chuẩn; token có thuế hoặc cơ chế khác hãy tạo pool thanh khoản V2.

### Q: Giá điền 1 nghĩa là gì?

**A:** Nghĩa là 1 token dự án = 1 coin bể gốc. Giá quyết định vị trí dải thanh khoản; điền sai hướng sẽ mở dải về phía bên kia giá hiện tại và phải rút pool làm lại.

### Q: Phí bao nhiêu?

**A:** Phí tạo pool 0.02 BNB, thêm Gas approve và tạo pool. Dòng 「Phí」trên trang hiển thị trực tiếp chi phí hiện tại.
