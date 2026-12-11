---
description: "Thêm và rút thanh khoản Cetus trên Sui: tăng giảm vị thế trong pool đã có."
---

# Hướng dẫn thêm và rút thanh khoản Cetus trên chuỗi Sui

Bài này hướng dẫn thêm hoặc rút thanh khoản trong pool đã có trên Cetus. Trước khi thao tác, hãy chắc chắn ví đã kết nối đúng mạng và số dư đủ trả Gas.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài và sao lưu ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Chuyển ví sang Mainnet và chuẩn bị đủ SUI trả Gas.
3. Chuẩn bị token cần thêm thanh khoản, hoặc đang có vị thế trong pool.

## Các bước thao tác

### 1. Xem pool

Mở [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

Nhập địa chỉ token cần tìm và nhấp 「Tất cả pool」:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Tra được thông tin pool đã tạo, nhấp vào dòng đó để vào trang chi tiết pool:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (468).png" alt=""><figcaption></figcaption></figure>

### 2. Thêm thanh khoản

Thường dùng trượt giá mặc định là được. Chọn số lượng thanh khoản muốn thêm, nhấp thêm thanh khoản, xác nhận giao dịch trong ví hiện ra là hoàn tất.

<figure><img src="../.gitbook/assets/en-sui3-cetus-add-amounts.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (470).png" alt=""><figcaption></figcaption></figure>

### 3. Rút thanh khoản

Thường dùng trượt giá mặc định, có thể chọn số lượng rút cụ thể (lượng token muốn thu về) hoặc rút theo phần trăm.

Chọn xong nhấp nút bên dưới, xác nhận giao dịch trong ví là hoàn tất việc rút.

<figure><img src="../.gitbook/assets/image (471).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (472).png" alt=""><figcaption></figcaption></figure>

## Kết quả và lưu ý

* Xác nhận giao dịch trong ví là việc thêm hoặc rút lên chuỗi ngay; xem thay đổi vị thế trên trang pool của Cetus.
* Kiểm tra mạng của ví trùng với mạng của pool và bảo đảm số dư đủ trả Gas.
* Quy trình này thực hiện trên nền tảng bên thứ ba Cetus, trượt giá, bậc phí và quy định lấy theo thông báo trên trang Cetus.
* Trước khi rút thanh khoản hãy xác nhận số lượng và phần trăm, giao dịch on-chain đã xác nhận thì không hoàn tác được.

## Câu hỏi thường gặp

### Q: Thêm thanh khoản thất bại thì làm gì?

**A:** Thường là do thiếu số dư, sai mạng hoặc trượt giá đặt quá thấp; nạp đủ số dư, chuyển đúng mạng hoặc tăng trượt giá vừa phải rồi thử lại.

### Q: Có rút một phần thanh khoản được không?

**A:** Được. Hỗ trợ rút theo số lượng chỉ định hoặc theo phần trăm.

### Q: Vì sao số token nhận được khác dự tính?

**A:** Do ảnh hưởng của giá trong pool và trượt giá, số thực nhận lấy theo kết quả giao dịch on-chain.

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
