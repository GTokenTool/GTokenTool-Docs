---
description: "Tạo một đợt IDO: đặt thời gian, hạn mức, tỷ giá và tối đa 8 cấp thưởng giới thiệu, chọn mẫu website dự án."
---

# Tạo IDO

IDO là cách dự án mở bán token công khai trên chuỗi: người dùng dùng loại coin chỉ định để đổi lấy token dự án theo tỷ giá cố định, tiền huy động được vào thẳng địa chỉ nhận bạn điền theo thời gian thực, người dùng mua xong thì vào trang IDO nhận token.

Khi tạo IDO, bạn đặt thời gian, hạn mức, tỷ giá và thưởng giới thiệu; tên dự án, Logo, Banner, liên kết mạng xã hội và token dự án bổ sung sau trong bảng điều khiển. Nền tảng thu 2% phí trên số tiền huy động.



## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), trong ví có coin gốc để trả phí triển khai và Gas.
2. Xác định người dùng dùng coin nào để tham gia (BNB hoặc một token ERC-20).
3. Nếu bật thưởng giới thiệu và chọn phát bằng token dự án, cần chuẩn bị token dự án và nạp trước vào bảng điều khiển.
4. Thông tin dự án: tên, Logo, Banner, website và liên kết mạng xã hội. Có thể bổ sung sau khi tạo.
5. Tùy chọn: một tên miền riêng. Chỉ cần khi muốn hiển thị dưới dạng website dự án, không ảnh hưởng việc tạo IDO.

## Các bước thao tác

### 1. Kết nối ví và chọn mạng

Mở [https://www.gtokentool.com/idov2?chainId=56](https://www.gtokentool.com/idov2?chainId=56), kết nối ví và chọn mạng. Phí triển khai và phí nền tảng đều hiển thị theo mạng hiện tại.

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Điền tham số IDO</p></figcaption></figure>

### 2. Đặt thời gian bắt đầu và kết thúc

<figure><img src="../.gitbook/assets/en-mx2-ido-1.png" alt=""><figcaption><p>Đặt thời gian bắt đầu và kết thúc mua</p></figcaption></figure>

* **Thời gian bắt đầu**: đến giờ này người dùng mới mua được.
* **Thời gian kết thúc**: phải sau thời gian bắt đầu.

Sau khi tạo, cả hai mốc thời gian đều sửa được trong bảng điều khiển.

### 3. Chọn coin người dùng thanh toán và tỷ giá quy đổi

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Chọn coin thanh toán và tỷ giá quy đổi</p></figcaption></figure>

* **Coin người dùng trả (coin huy động)**: quyết định người dùng lấy gì để mua, có thể chọn BNB hoặc điền địa chỉ ERC-20 bất kỳ. Đây không phải token dự án mà người dùng nhận cuối cùng.
* **Mua tối thiểu / Mua tối đa**: mức thấp nhất và cao nhất cho một địa chỉ. Để trống nghĩa là không giới hạn.
* **Tỷ giá**: điền 「1 coin tham gia đổi được bao nhiêu token dự án」, ví dụ điền `10000` là 1 BNB = 10.000 token dự án. Tỷ giá không sửa được sau khi tạo.
* **Địa chỉ nhận**: coin người dùng bỏ vào sẽ về thẳng địa chỉ này theo thời gian thực.

### 4. Cài thưởng giới thiệu (tùy chọn)

Bật 「Thưởng giới thiệu」 là có thể đặt tối đa **8 cấp** bậc thang; mỗi cấp trả thưởng cho người mời ở đúng cấp đó theo phần trăm số tiền người dùng mua, mỗi cấp tối đa 100%.

Chọn một trong hai cách phát:

* **Phát ngay bằng coin thanh toán**: thưởng mời trả thẳng bằng coin tham gia cho người mời ngay khi người dùng mua, nhận được luôn.
* **Phát bằng token dự án**: thưởng quy đổi thành token dự án và phát cùng lúc người dùng nhận phần mình mua. Chọn cách này cần liên kết token dự án và nạp trước trong bảng điều khiển.

<figure><img src="../.gitbook/assets/en-mx-ido-referral.png" alt=""><figcaption><p>Đặt bậc thang thưởng giới thiệu</p></figcaption></figure>

### 5. Địa chỉ vanity (tùy chọn)

Trong 「Địa chỉ vanity」 điền một đoạn hậu tố hex, nhấp `Bắt đầu quét`, trang sẽ tìm trong nền địa chỉ hợp đồng kết thúc bằng đoạn ký tự đó. Không quét vẫn tạo được, khi đó dùng địa chỉ sinh theo dấu thời gian.

### 6. Chọn mẫu website dự án

<figure><img src="../.gitbook/assets/en-mx2-ido-2.png" alt=""><figcaption><p>Chọn mẫu website dự án</p></figcaption></figure>

Khi tạo có thể chọn một bộ mẫu website cho đợt IDO này; sau đó bảng điều khiển mặc định dùng lại bộ đó:

* **#1 Cổ điển một cột**: đen tuyền tối giản.
* **#2 Bảng điều khiển không gian sâu**: đen và vàng, poster bên trái, bảng mua bên phải.
* **#3 Aurora**: chuyển sắc vũ trụ và hiệu ứng kính mờ.
* **#4 Tĩnh lặng**: giấy ngà thiền vị, poster toàn khổ kèm thẻ mua bên phải.
* **#5 Chân trời**: giấy kem, hình mở dần khi cuộn kèm bảng mua bên phải.

<figure><img src="../.gitbook/assets/en-mx-ido-templates.png" alt=""><figcaption><p>Chọn mẫu website dự án</p></figcaption></figure>

### 7. Kiểm tra phí và tạo

Cuối trang hiển thị phí dịch vụ triển khai và 「phí nền tảng 2% trên số tiền huy động」. Kiểm tra tham số rồi nhấp `Xác nhận tạo IDO`, trả phí triển khai và Gas trong ví.

Tạo thành công, trang cấp cho đợt IDO một tên miền tạm, mở trực tiếp được để xem website dự án.

<figure><img src="../.gitbook/assets/en-mx2-ido-submit.png" alt=""><figcaption><p>Kiểm tra phí rồi tạo IDO</p></figcaption></figure>

## Kết quả và lưu ý

Vào [IDO của tôi](https://www.gtokentool.com/idov2/list?chainId=56), chọn đợt IDO này và mở bảng điều khiển để tiếp tục:

* **Bổ sung thông tin dự án**: tên, giới thiệu, Logo, Banner, website, Telegram, Twitter… sẽ hiển thị trên website dự án.
* **Sửa thời gian và hạn mức**: thời gian bắt đầu/kết thúc, mua tối thiểu/tối đa mỗi địa chỉ và địa chỉ nhận đều chỉnh được.
* **Liên kết token dự án và nạp trước**: đặt địa chỉ token người dùng nhận cuối cùng, nạp token vào quỹ thưởng; còn đặt được người dùng có nhận ngay hay không.
* **Bật/tắt các tùy chọn**: cho phép mua nhiều lần, chế độ nhận thưởng suông (không tham gia IDO vẫn có thưởng giới thiệu), hiển thị tổng huy động, số private giả lập…
* **Sửa thưởng giới thiệu**: bậc thang giới thiệu vẫn điều chỉnh được.
* **Gắn tên miền riêng**: mua tên miền ở nhà cung cấp và trỏ theo hướng dẫn trong bảng điều khiển; gắn xong website dự án truy cập bằng tên miền của bạn. Không rõ cách trỏ thì nhờ quản trị viên hỗ trợ.

## Câu hỏi thường gặp

### Q: Tiền người dùng bỏ vào có qua nền tảng trước không?

**A:** Không. Khi người dùng thanh toán, tiền vào thẳng địa chỉ nhận bạn điền; nền tảng thu 2% phí trên số tiền huy động ngay lúc thanh toán.

### Q: Tạo xong có sửa được tỷ giá không?

**A:** Không. Tỷ giá chốt lúc tạo, muốn đổi chỉ có cách tạo đợt IDO mới. Thời gian, hạn mức và địa chỉ nhận thì chỉnh được trong bảng điều khiển.

### Q: Khi nào người dùng nhận được token dự án?

**A:** Phải liên kết token dự án và nạp trước vào quỹ thưởng trong bảng điều khiển, rồi phát theo cài đặt 「có nhận ngay hay không」. Chưa liên kết hoặc quỹ thưởng không đủ thì người dùng không nhận được.

### Q: Thưởng giới thiệu tối đa mấy cấp? Phát bằng gì?

**A:** Tối đa 8 cấp. Có thể phát ngay bằng coin thanh toán, hoặc quy đổi thành token dự án và phát cùng lúc người dùng nhận token.

### Q: Đổi được tên miền IDO không?

**A:** Được. Tạo xong sẽ có tên miền tạm; gắn tên miền riêng thì website dự án truy cập bằng tên miền của bạn. Tên miền phải tự mua và tự trỏ DNS ở nhà cung cấp.

### Q: Tạo IDO thất bại thường do đâu?

**A:** Thường do thời gian kết thúc sớm hơn thời gian bắt đầu, không đọc được địa chỉ coin tham gia, tỷ giá hoặc hạn mức sai định dạng, địa chỉ nhận không đúng, hoặc ví không đủ coin gốc trả phí. Trang liệt kê lý do cụ thể trước khi gửi.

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
