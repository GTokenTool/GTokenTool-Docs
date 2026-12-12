---
description: "Token chia thưởng NFT + LP: thuế giao dịch chia đồng thời cho người giữ NFT và LP; phí triển khai BSC 0.05 BNB"
---

# Token chia thưởng NFT + LP

Token chia thưởng NFT + LP chia phí mua bán đồng thời cho hai nhóm: địa chỉ nắm bộ sưu tập NFT chỉ định và LP đã thêm thanh khoản vào pool. Phù hợp dự án đã có cộng đồng NFT, muốn gắn NFT với token.

## Video hướng dẫn

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

Hợp đồng NFT chỉ dùng được bộ sưu tập do nền tảng phát hành và không thể đốt; dùng ERC-721 khác có thể khiến quét thẻ bị sót hoặc không phát được chia thưởng.

## Chuẩn bị

1. Một ví EVM: MetaMask hoặc bất kỳ ví trình duyệt nào hỗ trợ mạng đích. Cách cài xem [Hướng dẫn cài ví MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Phí: trên BSC, phí triển khai nền tảng của token chia thưởng NFT + LP là **0.05 BNB**; mạng khác lấy theo hiển thị trên trang tạo. Gas on-chain trả riêng.
3. Thông tin token: tên, ký hiệu, độ chính xác (mặc định 18) và tổng cung. Độ chính xác và tổng cung không đổi được sau khi lên chuỗi.
4. Địa chỉ hợp đồng NFT: chỉ hỗ trợ bộ sưu tập không thể đốt do nền tảng phát hành.
5. Cài đặt chia thưởng: chia thưởng mỗi NFT mỗi lần (tính theo coin chia thưởng, mặc định 0.005), số tiền thêm pool tối thiểu, sàn/route, coin bể gốc và coin chia thưởng.

## Các bước thao tác

### 1. Chọn mạng và kết nối ví

Mở trang phát hành [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), chọn mạng trong menu ở đầu trang, nhấp “Kết nối ví”ở góc phải trên và chọn **Injected**.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Chọn mạng trong menu ở đầu trang</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Chọn Injected khi kết nối ví</p></figcaption></figure>

### 2. Chọn NFT + LP và điền thông tin cơ bản

Trong “Chọn loại token”nhấp **Chia thưởng NFT + LP**, điền tên token, ký hiệu, độ chính xác, tổng cung và địa chỉ ví marketing.

<figure><img src="../.gitbook/assets/en-nft-form1-2026-12.png" alt=""><figcaption><p>Chọn chia thưởng NFT + LP và điền thông tin cơ bản</p></figcaption></figure>

### 3. Điền NFT, cặp giao dịch và chia thưởng

Lần lượt điền:

* **Địa chỉ hợp đồng NFT**: chỉ hỗ trợ bộ sưu tập NFT không thể đốt do nền tảng phát hành.
* **Chia thưởng mỗi NFT mỗi lần**: tính theo coin chia thưởng, mặc định 0.005; khi mua bán hoặc chuyển thường, hợp đồng kiểm tra số dư route chia thưởng và tự phát.
* **Số tiền thêm pool tối thiểu**: tính theo lượng coin của cặp thực tế chuyển vào Pair; dưới mức này giao dịch thêm pool sẽ rollback.
* **Sàn/route, coin bể gốc, coin chia thưởng**.

<figure><img src="../.gitbook/assets/en-nft-form2-2026-12.png" alt=""><figcaption><p>Điền hợp đồng NFT, số chia thưởng và cặp giao dịch</p></figcaption></figure>

### 4. Kiểm tra phí và triển khai

Xác nhận “Phí dịch vụ triển khai nền tảng lần này”là **0.05 BNB**, phí mạng của ví tính riêng. Nhấp “Tạo token”, kiểm tra mạng, phí nền tảng và Gas trong ví, xác nhận giao dịch rồi chờ lên chuỗi.

<figure><img src="../.gitbook/assets/en-nft-fee-2026-12.png" alt=""><figcaption><p>Kiểm tra phí nền tảng rồi nhấp “Tạo token”</p></figcaption></figure>

### 5. Sau khi triển khai

Trang hiển thị địa chỉ hợp đồng và lối vào “Quản lý token”. Muốn token mua bán được còn phải vào công cụ tạo pool thêm thanh khoản; có khối lượng giao dịch mới phát sinh chia thưởng NFT và LP.

## Kết quả và lưu ý

* Hợp đồng NFT phải là bộ sưu tập không thể đốt do nền tảng phát hành, nếu không có thể quét sót hoặc không phát được chia thưởng.
* Chia thưởng NFT và LP phát đồng thời; tỷ lệ hai phần cấu hình trong cài đặt phí.
* Chia thưởng đến từ phí mua bán; giao dịch ít thì chia rất ít.
* Mặc định chỉ thu thuế khi mua bán trên DEX; bật phí chuyển khoản thì chuyển giữa ví cũng bị thu.

## Câu hỏi thường gặp

### Q: Dùng hợp đồng NFT của mình được không?

**A:** Không khuyến nghị. Chỉ hỗ trợ bộ sưu tập NFT không thể đốt do nền tảng phát hành; dùng ERC-721 khác có thể khiến quét thẻ bị sót hoặc không phát được chia thưởng.

### Q: Chia thưởng NFT phát thế nào?

**A:** Khi mua bán hoặc chuyển thường, hợp đồng kiểm tra số dư route chia thưởng và tự phát theo số tiền đặt cho mỗi NFT cho người giữ NFT.

### Q: Chỉnh được tỷ lệ chia thưởng NFT và LP không?

**A:** Trong “Cài đặt phí mua bán”cấu hình riêng tỷ lệ chia thưởng NFT và chia thưởng LP.

### Q: Phát hành xong là giao dịch được à?

**A:** Không. Cần vào công cụ tạo pool thêm thanh khoản trước thì token mới mua bán được.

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

