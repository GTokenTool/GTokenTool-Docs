---
description: "Token lãi theo số dư (lãi kép): số dư tăng lãi kép theo lãi suất ngày; phí triển khai BSC 0.05 BNB"
---

# Token lãi theo số dư (lãi kép)

Token lãi theo số dư (lãi kép) trong thời gian đã đặt giúp số dư nắm giữ tăng lãi kép liên tục theo lãi suất ngày: số dư tự tăng theo thời gian, hết hạn thì dừng tăng và giữ giá trị cuối, không quay về vốn gốc.

## Video hướng dẫn

{% embed url="https://youtu.be/i4z7KIMp0WI" %}

Phù hợp dự án có ưu đãi nắm giữ dài hạn rõ ràng. Tham số lãi kép có thể đặt ngay khi triển khai, hoặc để tắt trước rồi bổ sung trong bảng điều khiển token; sau khi bắt đầu lãi kép tham số bị khóa.

## Chuẩn bị

1. Một ví EVM: MetaMask hoặc bất kỳ ví trình duyệt nào hỗ trợ mạng đích. Cách cài xem [Hướng dẫn cài ví MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Phí: trên BSC, phí triển khai nền tảng của token lãi theo số dư là **0.05 BNB**; mạng khác lấy theo hiển thị trên trang tạo. Gas on-chain trả riêng.
3. Thông tin token: tên, ký hiệu, độ chính xác (mặc định 18) và tổng cung. Độ chính xác và tổng cung không đổi được sau khi lên chuỗi.
4. Ví marketing: địa chỉ nhận phí marketing, có thể nhấp “Dùng ví hiện tại”để điền nhanh.
5. Tham số lãi kép: lãi suất ngày, thời điểm bắt đầu hiệu lực và số ngày hiệu lực; không bật thì sau triển khai không sinh lãi.

## Các bước thao tác

### 1. Chọn mạng và kết nối ví

Mở trang phát hành [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), chọn mạng trong menu ở đầu trang, nhấp “Kết nối ví”ở góc phải trên và chọn **Injected**.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Chọn mạng trong menu ở đầu trang</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Chọn Injected khi kết nối ví</p></figcaption></figure>

### 2. Chọn lãi theo số dư và điền thông tin cơ bản

Trong “Chọn loại token”nhấp **Token lãi theo số dư (lãi kép)**, điền tên token, ký hiệu, độ chính xác, tổng cung và địa chỉ ví marketing.

<figure><img src="../.gitbook/assets/en-interest-form1-2026-12.png" alt=""><figcaption><p>Chọn lãi theo số dư và điền thông tin cơ bản</p></figcaption></figure>

### 3. Đặt lãi kép và phí

Trong “Tùy chọn tính năng”bật “Cài đặt lãi kép”: điền lãi suất lãi kép ngày, thời điểm bắt đầu hiệu lực và số ngày hiệu lực; hết hạn số dư dừng tăng và giữ giá trị cuối.

Sau đó đặt thuế mua/bán và hoàn lưu marketing khi cần. Token lãi kép có logic giao dịch phức tạp hơn, Gas cũng cao hơn token chuẩn.

<figure><img src="../.gitbook/assets/en-interest-form2-2026-12.png" alt=""><figcaption><p>Đặt tham số lãi kép và phí</p></figcaption></figure>

### 4. Kiểm tra phí và triển khai

Xác nhận “Phí dịch vụ triển khai nền tảng lần này”là **0.05 BNB**, phí mạng của ví tính riêng. Nhấp “Tạo token”, kiểm tra mạng, phí nền tảng và Gas trong ví, xác nhận giao dịch rồi chờ lên chuỗi.

<figure><img src="../.gitbook/assets/en-interest-fee-2026-12.png" alt=""><figcaption><p>Kiểm tra phí nền tảng rồi nhấp “Tạo token”</p></figcaption></figure>

### 5. Sau khi triển khai

Trang hiển thị địa chỉ hợp đồng và lối vào “Quản lý token”. Muốn token mua bán được còn phải vào công cụ tạo pool thêm thanh khoản.

## Kết quả và lưu ý

* Trước khi bắt đầu lãi kép có thể sửa tham số; bắt đầu rồi là khóa, không sửa được nữa.
* Tắt lãi kép chỉ dừng sinh lãi, sau vẫn bật lại được.
* Hết hạn số dư dừng tăng và giữ giá trị cuối, không quay về vốn gốc.
* Không bật lãi kép khi triển khai thì sau có thể bổ sung trong bảng điều khiển token.
* Hợp đồng lãi kép Gas cao, không phù hợp giao dịch dày trên chuỗi Gas đắt.

## Câu hỏi thường gặp

### Q: Bắt đầu lãi kép rồi còn sửa lãi suất không?

**A:** Không. Trước khi bắt đầu có thể sửa, bắt đầu rồi tham số bị khóa.

### Q: Tắt lãi kép thì sao?

**A:** Chỉ dừng sinh lãi, số dư giữ giá trị hiện tại, sau vẫn bật lại được.

### Q: Hết hạn thì thế nào?

**A:** Hết hạn dừng tăng, số dư giữ giá trị cuối, không quay về vốn gốc.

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

