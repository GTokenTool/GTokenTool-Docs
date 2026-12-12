---
description: "Quy trình tạo token chuẩn: chọn mạng, kết nối ví, điền tên và tổng cung, triển khai; hợp đồng không có thuế giao dịch"
---

# Token chuẩn

Token chuẩn là loại dùng phổ biến nhất: hợp đồng sạch, không có thuế giao dịch hay cơ chế thêm, triển khai xong là dùng bình thường trong ví, DEX và trình duyệt khối. Loại này hỗ trợ 14 mạng EVM; biểu mẫu và các bước trên mọi mạng giống hệt nhau, chỉ khác tiêu chuẩn token và phí triển khai nền tảng.

## Video hướng dẫn

{% embed url="https://youtu.be/vVjm0lt3CGU" %}

Cần thuế giao dịch hoặc cơ chế chia thưởng thì xem trước [So sánh các loại token](dai-bi-lei-xing.md); danh sách mạng và phí xem tại [Phát hành đa chuỗi](../evm/start/duo-lian-zhi-chi.md).

## Chuẩn bị

1. Một ví EVM: MetaMask hoặc bất kỳ ví trình duyệt nào hỗ trợ mạng đích. Cách cài xem [Hướng dẫn cài ví MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Coin gốc của mạng đích: để trả phí triển khai nền tảng và Gas on-chain. BSC dùng BNB, Ethereum / Base / Arbitrum dùng ETH, các mạng khác dùng coin gốc tương ứng.
3. Thông tin token: tên, ký hiệu, độ chính xác (0–18, mặc định 18) và tổng cung. Độ chính xác và tổng cung không đổi được sau khi lên chuỗi.
4. Địa chỉ chủ sở hữu: mặc định là ví đang kết nối, có thể đổi sang địa chỉ khác; địa chỉ này trở thành chủ sở hữu token.
5. Địa chỉ hợp đồng: trước khi triển khai trang đã hiển thị địa chỉ hợp đồng mặc định; muốn địa chỉ dễ nhớ hơn có thể đổi sang địa chỉ vanity trước khi triển khai.

## Các bước thao tác

### 1. Chọn mạng và kết nối ví

Mở [trang tạo token](https://www.gtokentool.com/tokenfactory?chainId=56), chọn mạng muốn triển khai trong menu mạng ở đầu trang; cũng có thể thêm `?chainId=` vào thanh địa chỉ để mở thẳng mạng tương ứng.

Nhấp “Kết nối ví”ở góc phải trên, chọn **Injected** (ví tiện ích trình duyệt như MetaMask) trong hộp thoại, và xác nhận mạng hiện tại của ví khớp với trang.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Chọn mạng trong menu ở đầu trang</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Chọn Injected khi kết nối ví</p></figcaption></figure>

### 2. Chọn token chuẩn và điền thông tin

Trong “Chọn loại token”nhấp **Token chuẩn**, rồi điền thông tin cơ bản:

* **Tên token**: tên đầy đủ hiển thị trên ví và trang giá, ví dụ `GToken Demo`.
* **Ký hiệu token**: tên viết tắt, ví dụ `GTD`, thường 3–5 chữ in hoa.
* **Độ chính xác**: số chữ số thập phân, mặc định 18; điền 18 có độ tương thích tốt nhất.
* **Tổng cung**: số lượng mint một lần cho địa chỉ chủ sở hữu khi triển khai.
* **Địa chỉ chủ sở hữu**: mặc định là ví đang kết nối, có thể điền địa chỉ khác.

<figure><img src="../.gitbook/assets/en-bsc-form-2026-12.png" alt=""><figcaption><p>Điền thông tin token</p></figcaption></figure>

### 3. Kiểm tra phí và triển khai

Cuộn xuống khu vực “Triển khai”:

* **Địa chỉ hợp đồng** đã được tạo sẵn, dùng trực tiếp được; muốn địa chỉ dễ nhớ hơn thì nhấp “Muốn địa chỉ vanity?”để đổi.
* Xác nhận “Phí dịch vụ triển khai nền tảng lần này”khớp với mạng đã chọn; phí Gas của ví tính riêng, lấy theo lúc ký.

Nhấp “Tạo token”, kiểm tra mạng, phí nền tảng và Gas trong ví, xác nhận giao dịch rồi chờ lên chuỗi. Khi chưa kết nối ví, nút sẽ nhắc kết nối trước.

<figure><img src="../.gitbook/assets/en-bsc-fee-2026-12.png" alt=""><figcaption><p>Kiểm tra phí nền tảng rồi nhấp “Tạo token”</p></figcaption></figure>

### 4. Sau khi triển khai

Giao dịch được xác nhận, trang hiển thị địa chỉ hợp đồng của token mới và lối vào “Quản lý token”; các thao tác đổi tên, mint thêm sau này đều ở đó.

Sao chép địa chỉ hợp đồng, tìm trên trình duyệt khối của mạng tương ứng là thấy token và giao dịch triển khai. Token mới không tự xuất hiện trong danh sách tài sản của ví; cần “Thêm token / Nhập token”thủ công trong ví và dán địa chỉ hợp đồng.

## Kết quả và lưu ý

* Trang hiển thị địa chỉ hợp đồng và tra được trên trình duyệt khối của mạng tương ứng là triển khai thành công.
* Phí triển khai nền tảng thu theo mạng và loại token; Gas on-chain trả riêng; số tiền cụ thể lấy theo trang xác nhận của ví.
* Tên, ký hiệu, độ chính xác, tổng cung và địa chỉ hợp đồng không đổi được sau khi lên chuỗi; kiểm tra kỹ trước khi điền.
* Triển khai thất bại không mất phí nền tảng: tham số có vấn đề sẽ được nhắc trước khi ví ký, không phát sinh giao dịch.
* Phát hành chỉ là bước đầu; muốn mua bán được còn phải tự tạo pool, thêm thanh khoản.

## Câu hỏi thường gặp

### Q: Phát hành một token chuẩn trên BSC tốn bao nhiêu?

**A:** Phí triển khai nền tảng 0.05 BNB, Gas on-chain trả riêng, tổng lấy theo trang xác nhận của ví. Phí các mạng khác xem [Phát hành đa chuỗi](../evm/start/duo-lian-zhi-chi.md).

### Q: Điền độ chính xác và tổng cung thế nào?

**A:** Đại đa số token điền độ chính xác 18 để tương thích ví, DEX và sàn; tổng cung điền theo kế hoạch; cả hai đều không đổi được sau triển khai.

### Q: Triển khai thất bại có mất phí nền tảng không?

**A:** Không. Tham số có vấn đề sẽ được nhắc trước khi ví ký, không phát sinh giao dịch.

### Q: Tạo xong là giao dịch được ngay à?

**A:** Không. Token chuẩn chỉ mới triển khai; muốn giao dịch còn phải tạo bể thanh khoản trên DEX.

### Q: Muốn gắn logo hoặc công khai source thì sao?

**A:** Gắn logo xem [Cách gắn logo token](../dai-bi-zen-me-shang-tou-xiang-logo.md), xác minh công khai xem [Công khai source hợp đồng](open-source.md).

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

