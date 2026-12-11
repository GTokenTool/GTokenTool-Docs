---
description: "Triển khai hợp đồng bán NFT có mint trả phí và tối đa 8 cấp hoa hồng mời; đặt giá, coin thanh toán và hạn mức mỗi địa chỉ."
---

# Bán NFT

Bán NFT là triển khai trên chuỗi một hợp đồng có mint trả phí: người dùng mint NFT theo giá và coin thanh toán bạn đặt, người giới thiệu nhận hoa hồng theo từng cấp. Giá, coin thanh toán, số lượng tối đa và hạn mức mỗi địa chỉ đặt lúc tạo, sau đó vẫn chỉnh được trong bảng điều khiển.

Nếu chỉ cần một bộ sưu tập NFT mint tiếp được, không cần giá và hoa hồng, dùng [Tạo NFT](nft-minting.md) là đủ.



## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), trong ví có coin gốc để trả phí triển khai và Gas.
2. Tên, ký hiệu và mô tả của đợt bán.
3. Một ảnh NFT, có thể tải lên hoặc điền liên kết `ipfs://` / `https://`.
4. Tính trước giá mint, coin thanh toán, số lượng mint tối đa và hạn mức mỗi địa chỉ.
5. Nếu mở hoa hồng mời, vạch sẵn tỷ lệ cho tối đa 8 cấp.

## Các bước thao tác

### 1. Kết nối ví và chọn mạng

Mở [https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56), kết nối ví. Trang sẽ kiểm tra mạng hiện tại đã triển khai factory bán NFT hay chưa.

<figure><img src="../.gitbook/assets/en-ft-sale-form.png" alt=""><figcaption><p>Điền tham số bán NFT</p></figcaption></figure>

### 2. Điền thông tin cơ bản

<figure><img src="../.gitbook/assets/en-ft-sale-basics.png" alt=""><figcaption><p>Điền tên đợt bán, hợp đồng NFT và coin thanh toán</p></figcaption></figure>

* **Tên đợt bán**: ví dụ `G Token Pass`.
* **Ký hiệu đợt bán**: ví dụ `GTP`.
* **Mô tả đợt bán**: hiển thị trên trang mint.

### 3. Điền ảnh và tư liệu hiển thị

<figure><img src="../.gitbook/assets/en-ft-sale-artwork.png" alt=""><figcaption><p>Tải ảnh bìa và tư liệu hiển thị</p></figcaption></figure>

* **Ảnh NFT**: ảnh hiển thị trên trang mint, có thể tải lên hoặc dán liên kết.
* **Liên kết nhóm**: liên kết nhóm Telegram, ví dụ `https://t.me/gtoken`, hiển thị cho người tham gia.

### 4. Đặt quy tắc bán

<figure><img src="../.gitbook/assets/en-ft-sale-rules.png" alt=""><figcaption><p>Đặt giá, hạn mức mua và thời gian</p></figcaption></figure>

* **Giá mint**: người dùng trả bao nhiêu để mint một NFT.
* **Coin thanh toán**: chọn coin thanh toán thông dụng của chuỗi, hoặc tự điền địa chỉ ERC-20.
* **Số lượng mint tối đa**: đợt này bán tối đa bao nhiêu NFT.
* **Địa chỉ nhận**: tiền người dùng trả vào thẳng địa chỉ này theo thời gian thực, mặc định là ví hiện tại.
* **Hạn mức mint mỗi địa chỉ**: mỗi địa chỉ mint tối đa bao nhiêu; để trống nghĩa là không giới hạn.

### 5. Đặt hoa hồng mời (tùy chọn)

Tối đa 8 cấp, mỗi cấp trả cho người giới thiệu đúng cấp đó theo phần trăm số tiền mint. Nhấp `Thêm một cấp` để thêm tiếp, nhấp `✕` bên phải để xóa.

### 6. Kiểm tra phí và tạo

Cuối trang hiển thị:

* **Phí dịch vụ triển khai**: tính theo chuỗi hiện tại, lấy theo hiển thị trên trang.
* **Phí nền tảng**: thu 2% trên doanh số bán NFT.

Xác nhận rồi nhấp `Tạo đợt bán NFT`, trả phí và Gas trong ví. Tạo xong trang hiển thị địa chỉ hợp đồng bán.

<figure><img src="../.gitbook/assets/en-ft-sale-submit.png" alt=""><figcaption><p>Kiểm tra phí rồi tạo đợt bán</p></figcaption></figure>

## Kết quả và lưu ý

* Trong [NFT đang bán của tôi](https://www.gtokentool.com/nft/sales?chainId=56) xem toàn bộ hợp đồng bán đã tạo, nhấp 「Bảng điều khiển」 để quản lý.
* Trong bảng điều khiển sửa được giá mint, hoa hồng mời, hạn mức mint và mint tiếp được.
* Gửi liên kết đợt bán cho người dùng, họ tham gia mint theo đúng quy tắc bạn đặt.

## Câu hỏi thường gặp

### Q: Bán NFT và Tạo NFT khác nhau thế nào?

**A:** Tạo NFT chỉ triển khai một bộ sưu tập; Bán NFT triển khai hợp đồng bán có giá, coin thanh toán, giới hạn mua và hoa hồng mời, phù hợp bán công khai.

### Q: Có nhận thanh toán bằng token của mình không?

**A:** Được. Coin thanh toán hỗ trợ các coin thông dụng của chuỗi, cũng có thể tự điền địa chỉ token ERC-20 bất kỳ.

### Q: Hoa hồng tối đa mấy cấp?

**A:** Tối đa 8 cấp, mỗi cấp trả cho người giới thiệu đúng cấp đó theo phần trăm số tiền mint.

### Q: Tạo xong có sửa được giá và hạn mức không?

**A:** Được. Giá mint, hoa hồng mời và hạn mức mint đều chỉnh tiếp được trong bảng điều khiển.

### Q: Phí nền tảng thu thế nào?

**A:** Thu 2% trên doanh số bán NFT, quyết toán ngay khi người dùng trả tiền mint; lúc triển khai thu thêm một khoản phí dịch vụ triển khai.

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
