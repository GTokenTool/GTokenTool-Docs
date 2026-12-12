---
description: "Token thêm pool (chia thưởng LP): thuế giao dịch chia theo trọng số LP cho nhà cung cấp thanh khoản; phí triển khai BSC 0.05 BNB"
---

# Thêm pool (token chia thưởng LP)

Token thêm pool (chia thưởng LP) chia một phần phí mua bán theo trọng số LP cho những nhà cung cấp thanh khoản thật: địa chỉ đã thêm thanh khoản vào pool và nắm LP sẽ nhận chia theo phần của mình. Loại này phù hợp dự án muốn làm sâu pool, giảm trượt giá và khuyến khích làm market maker lâu dài.

## Video hướng dẫn

{% embed url="https://youtu.be/WJdb8kRyzGc" %}

Chia thưởng chỉ phát cho LP nên phải có thanh khoản trước; “Số tiền thêm pool tối thiểu”trên trang dùng để chặn giao dịch thêm pool dưới ngưỡng.

## Chuẩn bị

1. Một ví EVM: MetaMask hoặc bất kỳ ví trình duyệt nào hỗ trợ mạng đích. Cách cài xem [Hướng dẫn cài ví MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Phí: trên BSC, phí triển khai nền tảng của token thêm pool (chia thưởng LP) là **0.05 BNB**; mạng khác lấy theo hiển thị trên trang tạo. Gas on-chain trả riêng.
3. Thông tin token: tên, ký hiệu, độ chính xác (mặc định 18) và tổng cung. Độ chính xác và tổng cung không đổi được sau khi lên chuỗi.
4. Ví marketing: địa chỉ nhận phí marketing, có thể nhấp “Dùng ví hiện tại”để điền nhanh.
5. Cài đặt chia thưởng: số tiền thêm pool tối thiểu, sàn/route, coin bể gốc và coin chia thưởng.

## Các bước thao tác

### 1. Chọn mạng và kết nối ví

Mở trang phát hành [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), chọn mạng trong menu ở đầu trang, nhấp “Kết nối ví”ở góc phải trên và chọn **Injected**.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Chọn mạng trong menu ở đầu trang</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Chọn Injected khi kết nối ví</p></figcaption></figure>

### 2. Chọn thêm pool (chia thưởng LP) và điền thông tin cơ bản

Trong “Chọn loại token”nhấp **Thêm pool (token chia thưởng LP)**, điền tên token, ký hiệu, độ chính xác, tổng cung và địa chỉ ví marketing.

<figure><img src="../.gitbook/assets/en-lp-form1-2026-12.png" alt=""><figcaption><p>Chọn thêm pool (chia thưởng LP) và điền thông tin cơ bản</p></figcaption></figure>

### 3. Điền cặp giao dịch và cài đặt chia thưởng

“Số tiền thêm pool tối thiểu”điền theo lượng coin của cặp giao dịch thực tế chuyển vào Pair, ví dụ USDT điền 5, BNB điền lượng tương đương; giao dịch thêm pool dưới mức này sẽ bị rollback.

Tiếp theo chọn sàn/route, coin bể gốc và coin chia thưởng. Bật “Cài đặt phí mua bán”rồi đặt thuế mua/bán và tỷ lệ chia thưởng LP.

<figure><img src="../.gitbook/assets/en-lp-form2-2026-12.png" alt=""><figcaption><p>Điền số tiền thêm pool tối thiểu và chọn cặp giao dịch</p></figcaption></figure>

### 4. Kiểm tra phí và triển khai

Xác nhận “Phí dịch vụ triển khai nền tảng lần này”là **0.05 BNB**, phí mạng của ví tính riêng. Nhấp “Tạo token”, kiểm tra mạng, phí nền tảng và Gas trong ví, xác nhận giao dịch rồi chờ lên chuỗi.

<figure><img src="../.gitbook/assets/en-lp-fee-2026-12.png" alt=""><figcaption><p>Kiểm tra phí nền tảng rồi nhấp “Tạo token”</p></figcaption></figure>

### 5. Sau khi triển khai

Trang hiển thị địa chỉ hợp đồng và lối vào “Quản lý token”. Muốn token mua bán được còn phải tự tạo pool thêm thanh khoản; có LP và khối lượng giao dịch mới phát sinh chia thưởng.

## Kết quả và lưu ý

* Chia thưởng chỉ phát cho người nắm LP; địa chỉ không thêm pool không có chia thưởng LP.
* Giao dịch thêm pool dưới mức tối thiểu sẽ rollback; trước khi điền hãy xác nhận theo lượng coin thực tế của cặp.
* Chia thưởng đến từ phí mua bán; giao dịch ít thì chia rất ít.
* Mặc định chỉ thu thuế khi mua bán trên DEX; bật phí chuyển khoản thì chuyển giữa ví cũng bị thu.

## Câu hỏi thường gặp

### Q: Số tiền thêm pool tối thiểu nghĩa là gì?

**A:** Tính theo lượng coin của cặp giao dịch thực tế chuyển vào Pair; giao dịch thêm pool dưới mức này sẽ thất bại và rollback ngay.

### Q: Ai nhận được chia thưởng LP?

**A:** Địa chỉ đã thêm thanh khoản vào pool tương ứng và nắm LP, chia theo phần LP.

### Q: Không thêm pool có được chia thưởng không?

**A:** Không. Chia thưởng LP chỉ phát cho nhà cung cấp thanh khoản.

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

