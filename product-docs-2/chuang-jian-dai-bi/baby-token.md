---
description: "Token chia thưởng người giữ: thuế giao dịch đổi thành coin chia thưởng phát theo số nắm giữ; phí triển khai BSC 0.05 BNB"
---

# Token chia thưởng người giữ

Token chia thưởng người giữ đổi một phần phí mua bán thành coin chia thưởng chỉ định, phát theo trọng số nắm giữ cho người đạt yêu cầu nắm tối thiểu. Giữ càng nhiều, giữ càng lâu thì nhận càng nhiều.

## Video hướng dẫn

{% embed url="https://youtu.be/iSrT1XM9Aco" %}

Chia thưởng đến từ giao dịch thật, khối lượng giao dịch quyết định lượng chia; hợp đồng logic phức tạp hơn token chuẩn, Gas giao dịch cao hơn.

## Chuẩn bị

1. Một ví EVM: MetaMask hoặc bất kỳ ví trình duyệt nào hỗ trợ mạng đích. Cách cài xem [Hướng dẫn cài ví MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Phí: trên BSC, phí triển khai nền tảng của token chia thưởng người giữ là **0.05 BNB**; mạng khác lấy theo hiển thị trên trang tạo. Gas on-chain trả riêng.
3. Thông tin token: tên, ký hiệu, độ chính xác (mặc định 18) và tổng cung. Độ chính xác và tổng cung không đổi được sau khi lên chuỗi.
4. Ví marketing: địa chỉ nhận phí marketing, có thể nhấp “Dùng ví hiện tại”để điền nhanh.
5. Cài đặt chia thưởng: sàn/route, coin bể gốc và coin chia thưởng. Coin bể gốc và coin chia thưởng nên dùng ERC-20 chuẩn không thuế.

## Các bước thao tác

### 1. Chọn mạng và kết nối ví

Mở trang phát hành [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), chọn mạng trong menu ở đầu trang, nhấp “Kết nối ví”ở góc phải trên và chọn **Injected**.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Chọn mạng trong menu ở đầu trang</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Chọn Injected khi kết nối ví</p></figcaption></figure>

### 2. Chọn chia thưởng người giữ và điền thông tin cơ bản

Trong “Chọn loại token”nhấp **Chia thưởng người giữ**, điền tên token, ký hiệu, độ chính xác, tổng cung và địa chỉ ví marketing.

<figure><img src="../.gitbook/assets/en-holder-form1-2026-12.png" alt=""><figcaption><p>Chọn chia thưởng người giữ và điền thông tin cơ bản</p></figcaption></figure>

### 3. Điền cặp giao dịch và cài đặt chia thưởng

Trong “Cặp giao dịch và chia thưởng”chọn sàn/route, coin bể gốc và coin chia thưởng. Coin chia thưởng là token phát cho người giữ, ví dụ BNB hoặc stablecoin.

Trong “Tùy chọn tính năng”bật “Cài đặt phí mua bán”, đặt thuế mua/bán và tỷ lệ chia thưởng; các chi tiết như ngưỡng chia thưởng điền trong cài đặt mở ra. Với token chia thưởng, sau khi bật phí, phí chia thưởng mua và bán không được đồng thời bằng 0, nếu không sẽ không có chia thưởng.

<figure><img src="../.gitbook/assets/en-holder-form2-2026-12.png" alt=""><figcaption><p>Chọn coin chia thưởng và đặt phí</p></figcaption></figure>

### 4. Kiểm tra phí và triển khai

Xác nhận “Phí dịch vụ triển khai nền tảng lần này”là **0.05 BNB**, phí mạng của ví tính riêng. Nhấp “Tạo token”, kiểm tra mạng, phí nền tảng và Gas trong ví, xác nhận giao dịch rồi chờ lên chuỗi.

<figure><img src="../.gitbook/assets/en-holder-fee-2026-12.png" alt=""><figcaption><p>Kiểm tra phí nền tảng rồi nhấp “Tạo token”</p></figcaption></figure>

### 5. Sau khi triển khai

Trang hiển thị địa chỉ hợp đồng và lối vào “Quản lý token”. Muốn token mua bán được còn phải vào công cụ tạo pool thêm thanh khoản; có khối lượng giao dịch mới phát sinh chia thưởng.

## Kết quả và lưu ý

* Chia thưởng theo trọng số nắm giữ; địa chỉ không đạt yêu cầu nắm tối thiểu sẽ không nhận được.
* Chia thưởng đến từ phí mua bán; giao dịch ít thì chia rất ít.
* Phí chưa phân bổ hoặc đổi thất bại sẽ quay về ví marketing.
* Mặc định chỉ thu thuế khi mua bán trên DEX; bật phí chuyển khoản thì chuyển giữa ví cũng bị thu.
* Hợp đồng chia thưởng Gas cao, không phù hợp giao dịch dày trên chuỗi Gas đắt.

## Câu hỏi thường gặp

### Q: Làm sao để nhận được chia thưởng?

**A:** Nắm token và đạt yêu cầu nắm tối thiểu đặt trên trang; sau khi giao dịch phát sinh phí, hệ thống tự phân bổ theo trọng số nắm giữ.

### Q: Đổi được coin chia thưởng không?

**A:** Coin chia thưởng chọn khi triển khai; sau đó theo các mục sửa được hiển thị trên hợp đồng và bảng điều khiển.

### Q: Vì sao không có chia thưởng?

**A:** Trước hết xác nhận token có khối lượng giao dịch thật, phí chia thưởng không đặt bằng 0 và lượng nắm đạt ngưỡng.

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

