---
description: "Chọn PumpSwap trong trang tạo thanh khoản chung; phí nền tảng 0.08 SOL/pool, on-chain cỡ 0.01 SOL."
---

# Hướng dẫn tạo thanh khoản và mua trên PumpSwap

Công cụ **tạo pool thanh khoản** của GTokenTool gom việc tạo pool trên nhiều nền tảng vào một trang: kết nối ví rồi chọn tab nền tảng 「**PumpSwap**」, điền cặp token và số lượng (hoặc giá), ký là lên chuỗi. Lối vào hiện tại thống nhất là [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), bài này chỉ nói quy trình **PumpSwap**. Phí dịch vụ nền tảng là **0.08 SOL / pool** (thu một lần khi tạo pool). Trên chuỗi còn phí tạo pool/rent tài khoản của nền tảng giao dịch: cỡ **0.01 SOL** + phí mạng. Pool **PumpSwap**. Tạo xong có thể quản lý LP PumpSwap bằng các công cụ rút / đốt / rút hàng loạt.

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), kết nối với **Solana Mainnet**.
2. Ví để dư phí dịch vụ nền tảng **0.08 SOL / pool** cùng các khoản phí tạo pool on-chain nêu dưới đây; thêm ít SOL để trả phí mạng.
3. Chuẩn bị **token mục tiêu** cần thêm pool (SPL đồng nhất hoặc Token-2022; NFT không tạo pool được) và số dư token định giá.
4. Phí tạo pool on-chain của PumpSwap cỡ **0.01 SOL**, cộng **0.08 SOL** phí nền tảng và phí mạng.
5. Mạng thông suốt (dùng VPN/accelerator nếu cần).

## Các bước thao tác

### 1. Mở trang tạo thanh khoản và kết nối ví

Mở trang: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Ở góc phải trên, xác nhận đúng ngôn ngữ hiển thị và mạng **Solana Mainnet**, bấm 「Connect」để kết nối ví đang giữ token.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-pumpswap.png" alt="CreatePool PumpSwap khi chưa có dữ liệu"><figcaption><p>Tạo pool thanh khoản · PumpSwap (phí: 0.08 SOL mỗi lần tạo pool)</p></figcaption></figure>

### 2. Chọn tab nền tảng 「PumpSwap」

Trong các lựa chọn loại pool ở đầu trang, chọn nền tảng **PumpSwap** (hiện tại là tab nền tảng riêng, không có chữ 「AMM PumpSwap」). Mỗi nền tảng ứng với DEX / hợp đồng pool khác nhau, vị thế không dùng chung được.

Điền số lượng token cơ bản và token định giá theo trang; tạo xong lưu thông tin pool và LP. Nếu tài liệu cũ có nhắc khả năng gộp 「tạo và mua」, hãy theo nút và lựa chọn thực tế của CreatePool hiện tại (đừng nhập khóa riêng khi chưa kết nối ví).

### 3. Chọn cặp token và điền tham số

* **Số lượng token cơ bản**: lượng token mục tiêu
* **Số lượng token định giá**: lượng phía định giá
* **Giá khởi điểm**: hình thành từ tỷ lệ số lượng, kiểm tra trước khi ký

### 4. Kiểm tra phí rồi bấm tạo và ký

Dòng phí trên trang hiển thị phí dịch vụ nền tảng (**0.08 SOL / pool**). Khi giá khởi điểm và số lượng đã đúng, bấm nút tạo/xác nhận rồi ký trong ví.

{% hint style="warning" %}
Tạo pool là lập tức có pool giao dịch được. Lần đầu chỉ nên dùng số vốn chấp nhận mất; nếu Token-2022 mang extension nền tảng không hỗ trợ, trang sẽ chặn trước khi ký.
{% endhint %}

\### 5. Lưu thông tin pool

Tạo thành công thì lưu **địa chỉ pool** và chữ ký giao dịch, xác nhận ví đã nhận LP token hoặc NFT vị thế, rồi mới tính chuyện thêm thanh khoản hay khóa/đốt.

## Kết quả và lưu ý

* Phí dịch vụ nền tảng **0.08 SOL** / pool, cộng phí tạo pool on-chain và phí mạng.
* Tạo pool không phải khóa vĩnh viễn: sau này có thể [rút thanh khoản](remove-liquidity.md); muốn chứng minh "không rút đi được" thì dùng [đốt thanh khoản](burn-liquidity.md) hoặc [tạo khóa](../lock/create-lock.md).
* Vị thế tạo ở nền tảng A không tra được ở lối vào nền tảng B.

## Câu hỏi thường gặp

### Q: Tạo pool thanh khoản tốn bao nhiêu phí?

**A:** Nền tảng thu một lần **0.08 SOL / pool**. Cộng phí tạo pool/rent on-chain của DEX đã chọn và phí mạng, xem mục 「Chuẩn bị」của trang này và ghi chú hiện hành trên trang.

### Q: Có hỗ trợ Token-2022 không?

**A:** Có hỗ trợ SPL đồng nhất và Token-2022, nhưng mỗi nền tảng giao dịch chỉ nhận các extension trong danh sách cho phép; extension không hỗ trợ sẽ bị từ chối trước khi tạo pool. NFT (độ chính xác 0, tổng cung 1) không tạo pool được.

### Q: Có phải tạo Market ID OpenBook trước không?

**A:** Khi chọn **AMM V4**, quy trình tạo pool tự tạo, không cần điền Market ID trước. CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca không dùng market OpenBook.

### Q: Tạo pool có khóa token vĩnh viễn không?

**A:** Không. Bạn nhận LP hoặc NFT vị thế, sau này vẫn rút thanh khoản được. Chỉ khi đốt LP hoặc dùng công cụ khóa mới bị hạn chế rút ra.

### Q: Rút pool PumpSwap hàng loạt thế nào?

**A:** Dùng [rút thanh khoản hàng loạt](batch-remove-liquidity.md), 0.001 SOL mỗi vị thế.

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
