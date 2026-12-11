---
description: "Bot vốn hóa (bản cũ): giao diện và quy trình phiên bản trước"
---

# Bot vốn hóa (bản cũ)

> Đây là hướng dẫn bot vốn hóa bản cũ. Bản mới đã ra mắt; giao diện và tính năng xem [Bot vốn hóa](market-cap-robot.md).

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## Chuỗi và Swap được hỗ trợ

* ETH: Uniswap V2, Uniswap V3
* BSC: PancakeSwap V2, PancakeSwap V3, PancakeSwap V4(CLAMM), FOUR, Flap
* ARB: Uniswap V2, Uniswap V3
* BASE: Uniswap V2, Uniswap V3
* Polygon: QuickSwap V2, Uniswap V2, Uniswap V3
* X Layer: PotatoSwap V2
* Robinhood: Uniswap V2, Uniswap V3, Flap

## Quy trình thao tác

### 1. Kết nối ví

Bot vốn hóa: [https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

Vào trang, nhấp góc phải trên để kết nối ví (chọn MetaMask), sau đó chọn chuỗi; ví dụ dùng testnet BSC. Lưu ý mạng trong ví phải khớp chuỗi đã chọn để tránh mất mát không cần thiết.

<mark style="color:purple;">Phí không phải hội viên: 0.0001 BNB/lệnh, phí khác nhau theo chuỗi, lấy theo nhãn thực tế.</mark> Nhấp `Mở khóa quyền lợi hội viên` để đến trang mở hội viên.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>Kết nối ví</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>Chọn chuỗi</p></figcaption></figure>

### 2. Cấu hình cơ bản

Chọn sàn, nhập địa chỉ token và chọn/điền loại pool tương ứng. Chọn PancakeSwap V3 còn phải chọn mức phí pool.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>Cấu hình thông tin token</p></figcaption></figure>

Cấu hình xong nhấp `Tra pool` để xác nhận thông tin pool đúng. Tra pool thất bại thì kiểm tra lại thông tin pool.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>Tra pool</p></figcaption></figure>

### 3. Chọn chế độ và cấu hình tham số

Có bốn chế độ: bơm giá, xả giá, tạo khối lượng, mua thấp bán cao.

#### Chế độ bơm giá:

* **Cách tính mua:** số tiền, số lượng (hai bên nhập cùng giá trị là cố định)
* **Khoảng thời gian:** mặc định 8–15 giây, sửa được
* **Trượt giá:** bắt buộc, đặt theo nhu cầu
* **Cài đặt nâng cao:** không bắt buộc
* **Cách dùng ví:** tuần tự, ngẫu nhiên
* **Giá mục tiêu:** đạt giá mục tiêu thì dừng (<mark style="color:purple;">chế độ bơm giá, giá mục tiêu phải lớn hơn giá hiện tại</mark>)
* **gasLimit / gasPrice / ví giao dịch đồng thời:** nhiều ví mua bán cùng lúc (<mark style="color:purple;">bơm giá chỉ hỗ trợ mua một cú nhấp, cách tính mua phải chọn số tiền</mark>), đặt được số lần thực thi (mặc định 1)

Dùng ví giao dịch đồng thời thì trước hết nhấp `Ủy quyền`, rồi `Mua một cú nhấp`.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>Cấu hình chế độ bơm giá</p></figcaption></figure>

#### Chế độ xả giá:

* **Cách tính bán:** phần trăm, số tiền, số lượng (hai bên nhập cùng giá trị là cố định)
* **Khoảng thời gian:** mặc định 8–15 giây, sửa được
* **Trượt giá:** bắt buộc
* **Cài đặt nâng cao:** không bắt buộc
* **Cách dùng ví:** tuần tự, ngẫu nhiên
* **Giá mục tiêu:** đạt thì dừng (<mark style="color:purple;">xả giá, giá mục tiêu phải nhỏ hơn giá hiện tại</mark>)
* **gasLimit / gasPrice / ví giao dịch đồng thời:** nhiều ví mua bán cùng lúc (<mark style="color:purple;">xả giá chỉ hỗ trợ bán một cú nhấp, cách tính bán phải chọn số lượng hoặc phần trăm</mark>), đặt được số lần (mặc định 1)

Dùng ví đồng thời thì nhấp `Ủy quyền` rồi `Bán một cú nhấp`.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>Cấu hình chế độ xả giá</p></figcaption></figure>

#### Chế độ tạo khối lượng:

* **Xác suất mua:** nhập xong tự tính xác suất bán (mua 40% thì bán 60%)
* **Cách tính mua:** số tiền, số lượng
* **Cách tính bán:** phần trăm, số tiền, số lượng
* **Khoảng thời gian:** mặc định 8–15 giây, sửa được
* **Giá thấp nhất:** giá hiện tại thấp hơn thì dừng, mặc định 0 (không bắt buộc)
* **Giá cao nhất:** giá hiện tại cao hơn thì dừng, mặc định vô cùng (không bắt buộc)
* **Trượt giá:** bắt buộc
* **Cài đặt nâng cao:** không bắt buộc
* **Cách dùng ví:** tuần tự, ngẫu nhiên
* **gasLimit / gasPrice / ví giao dịch đồng thời:** nhiều ví mua bán cùng lúc (<mark style="color:purple;">chế độ tạo khối lượng không hỗ trợ</mark>), số lần mặc định 1

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>Cấu hình chế độ tạo khối lượng</p></figcaption></figure>

#### Chế độ mua thấp bán cao:

* **Cách tính mua:** số tiền, số lượng
* **Cách tính bán:** phần trăm, số tiền, số lượng
* **Khoảng thời gian:** mặc định 8–15 giây, sửa được
* **Giá thấp nhất:** dưới giá này bắt đầu mua, dùng để đỡ giá
* **Giá cao nhất:** trên giá này bắt đầu xả, dùng để giới hạn giá cao
* **Trượt giá:** bắt buộc
* **Cài đặt nâng cao:** không bắt buộc
* **Cách dùng ví:** tuần tự, ngẫu nhiên
* **gasLimit / gasPrice / ví giao dịch đồng thời:** nhiều ví mua bán cùng lúc (<mark style="color:purple;">mua thấp bán cao không hỗ trợ</mark>), số lần mặc định 1

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>Cấu hình chế độ mua thấp bán cao</p></figcaption></figure>

### 4. Nhập ví

Nhấp `Nhập ví`, nhập khóa riêng, nhấp `Nhập`.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>Nhập ví</p></figcaption></figure>

Nhập thành công, bên dưới hiển thị số dư ví, số dư coin bể gốc và token. Không hiển thị thì nhấp `Làm mới` để lấy số dư mới nhất. <mark style="color:purple;">Nên làm mới trước mỗi lần giao dịch để tránh thiếu số dư.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>Nhập ví thành công</p></figcaption></figure>

### 5. Bắt đầu giao dịch

Nhấp `Bắt đầu`. Không đặt giá mục tiêu hoặc không bật ví giao dịch đồng thời thì phải tự nhấp `Dừng`. Giao dịch thành công sẽ hiện mã; nhấp mã để mở trình duyệt khối xem chi tiết.

#### Bơm giá:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>Nhật ký chế độ bơm giá</p></figcaption></figure>

Nhấp `Làm mới` để xem mua thành công chưa.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>Kết quả chế độ bơm giá</p></figcaption></figure>

#### Xả giá:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>Nhật ký chế độ xả giá</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>Kết quả chế độ xả giá</p></figcaption></figure>

#### Tạo khối lượng:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>Nhật ký tạo khối lượng</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>Kết quả tạo khối lượng</p></figcaption></figure>

#### Mua thấp bán cao:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>Nhật ký mua thấp bán cao</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>Kết quả mua thấp bán cao</p></figcaption></figure>

### 6. Chức năng khác

#### Tạo ví:

Nhấp `Tạo ví`, nhập số lượng, nhấp `Xác định`. <mark style="color:purple;">Lưu ý: tạo ví sẽ ghi đè ví đã có và không tìm lại được. Nhất định lưu khóa riêng ví đã có trước.</mark> <mark style="color:purple;background-color:purple;">Miễn phí.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>Tạo ví</p></figcaption></figure>

Tạo xong nhấp `Xuất khóa riêng`. <mark style="color:purple;">Xác nhận file tải đầy đủ để tránh mất mát.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>Xuất khóa riêng</p></figcaption></figure>

#### Chuyển khoản:

Nhấp nút `Chuyển khoản` cạnh token để chuyển token trong ví kết nối cho từng ví. <mark style="color:purple;">Mỗi lần chuyển 0.02 BNB do ví kết nối trả, hội viên giảm một nửa.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>Chuyển khoản hàng loạt</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>Chuyển khoản thành công</p></figcaption></figure>

#### Bán một ví:

Nhấp `Bán` sau ví tương ứng để bán toàn bộ token trong ví đó. <mark style="color:purple;">Phí như chế độ xả giá,</mark> <mark style="color:purple;background-color:purple;">hội viên miễn phí.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>Bán một ví</p></figcaption></figure>

#### Xả sạch một cú nhấp:

Nhấp `Xả sạch một cú nhấp` để bán token trong mọi ví. <mark style="color:purple;">Phí như xả giá,</mark> <mark style="color:purple;background-color:purple;">hội viên miễn phí.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>Xả sạch một cú nhấp</p></figcaption></figure>

#### Thu gom:

Nhấp nút thu gom cạnh token để gom token mọi ví về ví chỉ định. <mark style="color:purple;background-color:purple;">Miễn phí.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>Thu gom hàng loạt</p></figcaption></figure>

## Câu hỏi thường gặp

### Q: Ví mua/bán hàng loạt có bị nhận là kẹp giá hoặc bot không?

**A:** Không. Kẹp giá và bot lợi dụng front-run khối, dễ nhận biết. Giao dịch của hệ thống quản lý vốn hóa đều là giao dịch bình thường, không bị nhận là bot.

### Q: Nền tảng có lấy khóa riêng của bạn không?

**A:** Tuyệt đối không. Khóa riêng không lưu trên nền tảng, mọi thao tác chạy ở frontend, yên tâm sử dụng.

### Q: Nhập tối đa bao nhiêu ví?

**A:** Để ổn định và mượt, nên nhập dưới 100 ví một lần.

### Q: Phí chuyển khoản các chuỗi (hội viên giảm nửa)?

**A:** Khác nhau theo chuỗi, lấy theo nhãn trang:

* Ethereum: 0.002 ETH
* BSC: 0.02 BNB
* Arbitrum: 0.002 ETH
* Base: 0.002 ETH
* Polygon: 0 POL
* X Layer: 0.05 OKB
* Robinhood: 0.002 ETH

### Q: Phí không phải hội viên các chuỗi?

**A:** Khác nhau theo chuỗi, lấy theo nhãn trang:

* Ethereum: 0.00003 ETH
* BSC: 0.0001 BNB
* Arbitrum: 0.00003 ETH
* Base: 0.00003 ETH
* Polygon: 0.2 POL
* X Layer: 0.001 OKB
* Robinhood: 0.00003 ETH

### Q: Các lỗi thường gặp?

* Có Gas nhưng thiếu coin bể gốc

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* Đủ coin bể gốc nhưng thiếu Gas

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* Thiếu cả Gas và coin bể gốc

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>
