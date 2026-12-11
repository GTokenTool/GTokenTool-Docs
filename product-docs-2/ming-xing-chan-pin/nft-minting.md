---
description: "Triển khai bộ sưu tập NFT ERC-721: đặt tên, ký hiệu, mô tả, số lượng và ảnh bìa; tạo xong vẫn mint tiếp được."
---

# Tạo NFT

Tạo NFT là triển khai một bộ sưu tập ERC-721 trên chuỗi. Sau khi tạo, bộ sưu tập mint tiếp được cho địa chỉ bất kỳ; tên, ký hiệu, mô tả và ảnh bìa đều sửa được trong bảng điều khiển.

Trang này chỉ tạo bộ sưu tập, không có bán trả phí và hoa hồng mời. Muốn bán NFT có thu phí, xem [Bán NFT](nft-sale.md).



## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), trong ví có coin gốc để trả phí triển khai và Gas.
2. Tên, ký hiệu và mô tả của NFT.
3. Một ảnh bìa. Có thể tải ảnh lên hoặc điền thẳng liên kết `ipfs://` hay `https://`.
4. Tính trước giới hạn số lượng phát hành; trang hỗ trợ tối đa 7.000.

## Các bước thao tác

### 1. Kết nối ví và chọn mạng

Mở [https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56), kết nối ví. Mạng hiện tại phải đã triển khai factory bộ sưu tập NFT; trang sẽ báo ngay có hỗ trợ hay không.

<figure><img src="../.gitbook/assets/en-ft-nft-collection-form.png" alt=""><figcaption><p>Điền thông tin bộ sưu tập NFT</p></figcaption></figure>

### 2. Điền thông tin bộ sưu tập

<figure><img src="../.gitbook/assets/en-ft-nft-fields.png" alt=""><figcaption><p>Điền tên, ký hiệu, số lượng, địa chỉ sở hữu và ảnh bìa</p></figcaption></figure>

* **Tên NFT**: tên bộ sưu tập, ví dụ `G Token Pass`.
* **Ký hiệu NFT**: ký hiệu của bộ sưu tập, ví dụ `GTP`.
* **Mô tả NFT**: ghi vào hợp đồng, để trống được.
* **Số lượng NFT**: số lượng phát hành tối đa của bộ sưu tập, không quá 7.000.
* **Địa chỉ sở hữu**: mặc định là ví hiện tại, đổi sang địa chỉ khác được.
* **Logo Url**: tải ảnh bìa lên, hoặc dán thẳng liên kết ảnh.

Trang tính trước địa chỉ hợp đồng sau khi triển khai để bạn đối chiếu.

### 3. Tạo

Kiểm tra phí triển khai rồi nhấp `Tạo NFT`, trả phí và Gas trong ví. Tạo xong trang hiển thị địa chỉ hợp đồng NFT.

<figure><img src="../.gitbook/assets/en-ft-nft-submit.png" alt=""><figcaption><p>Kiểm tra phí triển khai rồi nhấp 「Tạo NFT」</p></figcaption></figure>

## Kết quả và lưu ý

* Trong [NFT của tôi](https://www.gtokentool.com/nft/mine?chainId=56) xem toàn bộ bộ sưu tập đã tạo, nhấp 「Bảng điều khiển」 để quản lý.
* Trong bảng điều khiển sửa được tên, ảnh bìa và mint tiếp cho địa chỉ bất kỳ.
* Muốn có giá, giới hạn mua và hoa hồng giới thiệu thì dùng [Bán NFT](nft-sale.md) để triển khai riêng một hợp đồng bán.

## Câu hỏi thường gặp

### Q: Tạo NFT và Bán NFT khác nhau thế nào?

**A:** Tạo NFT chỉ triển khai một bộ sưu tập, sau đó mint theo nhu cầu; Bán NFT triển khai hợp đồng bán có giá, coin thanh toán, giới hạn mua và hoa hồng mời, phù hợp bán công khai.

### Q: Một bộ sưu tập phát hành tối đa bao nhiêu NFT?

**A:** Trang giới hạn tối đa 7.000.

### Q: Hỗ trợ những định dạng ảnh nào?

**A:** Các định dạng thông dụng như JPG, PNG, GIF, SVG… đều được; cũng có thể điền thẳng liên kết `ipfs://` hoặc `https://`.

### Q: Tạo xong có sửa được tên và ảnh bìa không?

**A:** Được. Sau khi tạo bộ sưu tập, tên, ký hiệu, mô tả và ảnh bìa đều sửa được trong bảng điều khiển.

### Q: NFT tạo ra nằm trên chuỗi nào?

**A:** Chính mạng bạn đang chọn. Đổi mạng thì tạo ra hợp đồng trên chuỗi khác.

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
