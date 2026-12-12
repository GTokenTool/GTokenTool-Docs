---
description: "Token hoàn lưu marketing: thuế giao dịch tự vào ví marketing và hoàn về thanh khoản; phí triển khai BSC 0.05 BNB"
---

# Token hoàn lưu marketing

Token hoàn lưu marketing thu phí từ giao dịch mua bán, tự động vào ví marketing, hoàn về bể thanh khoản, cũng có thể chọn đốt. Vốn marketing tích lũy dần theo giao dịch thật, không phụ thuộc việc thu tiền thủ công từng lần, phù hợp dự án cần ngân sách quảng bá dài hạn.

## Video hướng dẫn

{% embed url="https://youtu.be/St1s7sSG4ug" %}

Thuế mua và thuế bán đặt riêng được; phần hoàn lưu tiếp tục bổ sung vào pool, giúp thanh khoản dày lên theo khối lượng giao dịch.

## Chuẩn bị

1. Một ví EVM: MetaMask hoặc bất kỳ ví trình duyệt nào hỗ trợ mạng đích. Cách cài xem [Hướng dẫn cài ví MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Phí: trên BSC, phí triển khai nền tảng của token hoàn lưu marketing là **0.05 BNB**; mạng khác lấy theo hiển thị trên trang tạo. Gas on-chain trả riêng.
3. Thông tin token: tên, ký hiệu, độ chính xác (mặc định 18) và tổng cung. Độ chính xác và tổng cung không đổi được sau khi lên chuỗi.
4. Ví marketing: địa chỉ nhận phí marketing, có thể nhấp “Dùng ví hiện tại”để điền nhanh.
5. Cặp giao dịch: sàn/route và coin bể gốc, nên dùng ERC-20 chuẩn không thuế.

## Các bước thao tác

### 1. Chọn mạng và kết nối ví

Mở trang phát hành [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), chọn mạng trong menu ở đầu trang, nhấp “Kết nối ví”ở góc phải trên và chọn **Injected** (ví tiện ích trình duyệt như MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Chọn mạng trong menu ở đầu trang</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Chọn Injected khi kết nối ví</p></figcaption></figure>

### 2. Chọn token hoàn lưu marketing và điền thông tin cơ bản

Trong “Chọn loại token”nhấp **Token hoàn lưu marketing**, điền tên token, ký hiệu, độ chính xác, tổng cung và địa chỉ ví marketing.

<figure><img src="../.gitbook/assets/en-marketing-form1-2026-12.png" alt=""><figcaption><p>Chọn token hoàn lưu marketing và điền thông tin cơ bản</p></figcaption></figure>

### 3. Điền cặp giao dịch và tùy chọn tính năng

Trong “Cặp giao dịch và chia thưởng”chọn sàn/route và coin bể gốc, ví dụ PancakeSwap V2 + BNB. Phí hoàn lưu sẽ tự thêm lại vào pool này.

Mở “Tùy chọn tính năng”khi cần: cài đặt mở bán, cài đặt phí mua bán (tỷ lệ marketing/hoàn lưu/đốt), diệt bot, tăng địa chỉ nắm giữ, bật giới hạn mua, phí chuyển khoản, hoa hồng giới thiệu. Không bật “Cài đặt phí mua bán”thì không thu thuế mua bán, các tùy chọn giới hạn mua… cũng không có hiệu lực.

<figure><img src="../.gitbook/assets/en-marketing-form2-2026-12.png" alt=""><figcaption><p>Chọn cặp giao dịch, cấu hình phí và tính năng khi cần</p></figcaption></figure>

### 4. Kiểm tra phí và triển khai

Xác nhận “Phí dịch vụ triển khai nền tảng lần này”là **0.05 BNB**, phí mạng của ví tính riêng. Nhấp “Tạo token”, kiểm tra mạng, phí nền tảng và Gas trong ví, xác nhận giao dịch rồi chờ lên chuỗi.

<figure><img src="../.gitbook/assets/en-marketing-fee-2026-12.png" alt=""><figcaption><p>Kiểm tra phí nền tảng rồi nhấp “Tạo token”</p></figcaption></figure>

### 5. Sau khi triển khai

Trang hiển thị địa chỉ hợp đồng và lối vào “Quản lý token”. Muốn token mua bán được còn phải vào công cụ tạo pool thêm thanh khoản.

## Kết quả và lưu ý

* Phí bán vào ví marketing, phần hoàn lưu tự bổ sung thanh khoản, tỷ lệ đốt do bạn quyết định trong cài đặt phí.
* Thuế mua và bán có thể khác nhau; tỷ lệ điền riêng trong cài đặt phí mua bán.
* Mặc định chỉ thu thuế khi mua bán trên DEX; bật phí chuyển khoản thì chuyển giữa ví cũng bị thu.
* Sau triển khai sửa được tham số nào lấy theo hiển thị của bảng điều khiển token.

## Câu hỏi thường gặp

### Q: Phí marketing phân bổ thế nào?

**A:** Trong “Cài đặt phí mua bán”đặt riêng tỷ lệ marketing, hoàn lưu và đốt; phần marketing vào ví marketing, phần hoàn lưu thêm lại vào bể gốc, phần đốt vào địa chỉ lỗ đen.

### Q: Không bật phí mua bán thì sao?

**A:** Không thu thuế mua/bán và không phát sinh hoàn lưu marketing; các thiết lập như giới hạn mua mỗi lệnh cũng không có hiệu lực.

### Q: Chuyển khoản có bị thuế không?

**A:** Mặc định chỉ thu thuế khi mua bán trên DEX; bật “Phí chuyển khoản”thì chuyển giữa ví cũng bị thu.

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

