---
description: "Tạo pool Cetus trên Sui: tạo pool CLMM và bơm thanh khoản ban đầu."
---

# Hướng dẫn tạo pool và thêm thanh khoản Cetus trên chuỗi Sui

Cetus là một trong những sàn giao dịch phi tập trung (DEX) lớn của hệ sinh thái Sui, vận hành theo cơ chế tương tự Uniswap V3 với giao thức cốt lõi là CLMM (nhà tạo lập thị trường thanh khoản tập trung). Bài này trình bày toàn bộ quy trình tạo pool và bơm thanh khoản ban đầu trên Cetus.

Lưu ý: Cetus không tạo được pool AMM, chỉ tạo được pool CLMM.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài và sao lưu ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Trong ví có đủ SUI để trả Gas.
3. Chuẩn bị hai token để tạo thành cặp, và kiểm tra số dư đủ để bơm thanh khoản ban đầu.

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## Các bước thao tác

### 1. Kết nối ví

Mở trang chính thức của Cetus: [https://app.cetus.zone/](https://app.cetus.zone/), nhấp nút “Kết nối ví”ở góc phải trên.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

Chọn ứng dụng ví bạn đang dùng:

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

Kết nối thành công, góc phải trên sẽ hiển thị địa chỉ ví. Nhấp **Earn** → **Pools** ở góc trái trên, hoặc mở thẳng [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. Vào trang tạo pool

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. Chọn cặp token

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

Sửa cặp token: nhấp vào token muốn đổi để chọn token khác, có thể nhập địa chỉ token để tìm; ví dụ chọn SUI và GToken (token tự phát hành).

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

Chọn xong nhấp continue để sang bước tiếp theo:

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. Chọn số lượng nạp và đưa token vào pool

Chỉ định số lượng nạp, phần token này sẽ được đưa vào pool khi tạo xong:

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

Nhấp tạo:

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

Kiểm tra thông tin pool vừa đặt, chắc chắn đúng rồi nhấp nút:

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

Nhấp xong sẽ hiện cửa sổ xác nhận giao dịch của ví:

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

Xác nhận giao dịch là hoàn tất việc tạo pool và thêm thanh khoản:

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. Tra pool vừa tạo

Quay lại trang ở bước một, nhập địa chỉ token và nhấp “Tất cả pool”. Giao diện Cetus thường cần khoảng 3 phút để hiển thị pool mới:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Có thể tra thông tin pool vừa tạo:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## Kết quả và lưu ý

* Xác nhận giao dịch là pool được tạo, thanh khoản được bơm ngay khi giao dịch xác nhận.
* Cetus chỉ tạo được pool CLMM; cần pool AMM thì dùng nền tảng khác.
* Pool mới có thể chậm hiển thị trên giao diện khoảng 3 phút, đây là bình thường.
* Quy trình này thực hiện trên nền tảng bên thứ ba Cetus, Gas và quy định tạo pool lấy theo thông báo trên trang Cetus.

## Câu hỏi thường gặp

### Q: Vì sao không tạo được pool AMM?

**A:** Cetus chỉ hỗ trợ pool thanh khoản tập trung CLMM, không hỗ trợ pool AMM truyền thống; cần pool AMM thì dùng nền tảng có hỗ trợ AMM.

### Q: Tạo pool xong mà giao diện chưa thấy?

**A:** Giao diện Cetus chậm khoảng 3 phút, chờ một lúc rồi tìm lại địa chỉ token là được.

### Q: Số lượng nạp có vào pool ngay không?

**A:** Có. Khi giao dịch tạo pool được xác nhận, số token đã chỉ định cũng được đưa vào pool.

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
