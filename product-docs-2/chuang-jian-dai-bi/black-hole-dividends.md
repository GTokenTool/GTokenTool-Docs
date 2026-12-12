---
description: "Token chia thưởng lỗ đen: một phần thuế giao dịch bị đốt, một phần thưởng cho người đốt; phí triển khai BSC 0.01 BNB"
---

# Hướng dẫn phát hành token chia thưởng lỗ đen

Token chia thưởng lỗ đen thu phí từ giao dịch mua bán: một phần chuyển vào địa chỉ lỗ đen để đốt, một phần thưởng cho người nắm giữ chủ động chuyển token vào địa chỉ lỗ đen. Dùng coin nào để chia, thuế chia thế nào đều chọn khi triển khai; coin chia thưởng không đổi được sau triển khai.

Việc chia thưởng dựa vào khối lượng giao dịch thật và hành vi đốt chủ động của người dùng, không tự sinh ra. Hợp đồng loại này logic phức tạp, Gas giao dịch cao, không khuyến nghị dùng trên chuỗi Gas đắt như ETH.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=N_6A1fiSdr8" %}

## Chuẩn bị

1. Một ví EVM: MetaMask hoặc bất kỳ ví trình duyệt nào hỗ trợ mạng đích. Cách cài xem [Hướng dẫn cài ví MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Phí: trên BSC, phí triển khai nền tảng của token chia thưởng lỗ đen là **0.01 BNB**; mạng khác lấy theo hiển thị trên trang tạo. Gas on-chain trả riêng.
3. Thông tin token: tên, ký hiệu, độ chính xác (mặc định 18) và tổng cung. Độ chính xác và tổng cung không đổi được sau khi lên chuỗi.
4. Ví marketing: địa chỉ nhận phí marketing, có thể nhấp “Dùng ví hiện tại”để điền nhanh.
5. Cài đặt chia thưởng: sàn/route, coin bể gốc và coin chia thưởng. Coin bể gốc và coin chia thưởng nên dùng ERC-20 chuẩn không thuế; coin chia thưởng không đổi được sau triển khai.

## Các bước thao tác

### 1. Chọn mạng và kết nối ví

Mở trang phát hành [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), chọn mạng trong menu ở đầu trang, nhấp “Kết nối ví”ở góc phải trên và chọn **Injected** (ví tiện ích trình duyệt như MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Chọn mạng trong menu ở đầu trang</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Chọn Injected khi kết nối ví</p></figcaption></figure>

### 2. Chọn chia thưởng lỗ đen và điền thông tin cơ bản

Trong “Chọn loại token”nhấp **Chia thưởng lỗ đen**, rồi điền tên token, ký hiệu, độ chính xác, tổng cung và địa chỉ ví marketing.

<figure><img src="../.gitbook/assets/en-blackhole-form1-2026-12.png" alt=""><figcaption><p>Chọn chia thưởng lỗ đen và điền thông tin cơ bản</p></figcaption></figure>

### 3. Điền cặp giao dịch và chia thưởng

Trong “Cặp giao dịch và chia thưởng”chọn sàn/route, coin bể gốc và coin chia thưởng, ví dụ PancakeSwap V2 + BNB + BNB.

Mở các “Tùy chọn tính năng”khi cần; mỗi công tắc mở ra có cài đặt chi tiết riêng:

* **Cài đặt mở bán**: mở ngay hoặc hẹn giờ; không mở thì sau khi phát hành giao dịch vẫn tắt, có thể bật sau trong bảng điều khiển.
* **Cài đặt phí mua bán**: đặt thuế mua/bán riêng, chia theo tỷ lệ vào ví marketing, lỗ đen, bể thanh khoản và chia thưởng.
* **Diệt bot**: địa chỉ giao dịch trong số giây chỉ định sau khi mở bán sẽ bị đưa vào danh sách đen.
* **Tăng địa chỉ nắm giữ**: mỗi giao dịch phân phối đơn vị token nhỏ nhất cho một số địa chỉ ngẫu nhiên.
* **Bật giới hạn mua**: giới hạn mua bán mỗi lệnh và số nắm tối đa mỗi địa chỉ.
* **Phí chuyển khoản**: chuyển giữa các ví cũng bị thu thuế (mặc định chỉ thu thuế khi mua bán trên DEX).
* **Hoa hồng giới thiệu**: người dùng chuyển 1 token này để liên kết cấp trên, hoa hồng theo cấp.

<figure><img src="../.gitbook/assets/en-blackhole-form2-2026-12.png" alt=""><figcaption><p>Chọn cặp giao dịch và coin chia thưởng, mở tùy chọn tính năng khi cần</p></figcaption></figure>

### 4. Kiểm tra phí và triển khai

Cuộn xuống khu vực “Triển khai”, xác nhận phí dịch vụ triển khai nền tảng là **0.01 BNB**, phí mạng của ví tính riêng. Nhấp “Tạo token”, kiểm tra mạng, phí nền tảng và Gas trong ví, xác nhận giao dịch rồi chờ lên chuỗi.

<figure><img src="../.gitbook/assets/en-blackhole-fee-2026-12.png" alt=""><figcaption><p>Kiểm tra phí nền tảng rồi nhấp “Tạo token”</p></figcaption></figure>

### 5. Sau khi triển khai

Trang hiển thị địa chỉ hợp đồng và lối vào “Quản lý token”. Token sau khi tạo chỉ chuyển khoản được, chưa giao dịch được; cần vào công cụ tạo pool thêm thanh khoản mới mua bán được.

## Kết quả và lưu ý

* Coin chia thưởng cố định khi triển khai, sau đó không sửa được.
* Địa chỉ lỗ đen không có khóa riêng tư (`0x000000000000000000000000000000000000dEaD`), việc đốt không thể hoàn tác.
* Mặc định chỉ thu thuế khi mua bán trên DEX; bật phí chuyển khoản thì chuyển giữa ví cũng bị thu.
* Chia thưởng phụ thuộc khối lượng giao dịch thật và hành vi đốt; giao dịch ít thì chia rất ít.
* Logic phức tạp, Gas giao dịch cao hơn token chuẩn; không khuyến nghị dùng trên chuỗi Gas đắt.

## Câu hỏi thường gặp

### Q: Chia thưởng tính thế nào?

**A:** Chia theo tỷ lệ số lượng người dùng đốt trên tổng lượng đốt toàn mạng; đốt càng nhiều tỷ lệ càng cao. Coin chia thưởng và tỷ lệ phân bổ được đặt khi triển khai.

### Q: Đổi được coin chia thưởng không?

**A:** Không. Coin chia thưởng ghi vào hợp đồng khi triển khai, sau đó không sửa được.

### Q: Chuyển khoản có bị thuế không?

**A:** Mặc định chỉ thu thuế khi mua bán trên DEX, chuyển giữa ví không thu; nếu bật “Phí chuyển khoản”thì chuyển khoản cũng bị thu.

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
