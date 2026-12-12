---
description: "Đốt token trên Sui: hủy số token đang giữ ngay trên trang quản lý token."
---

# Hướng dẫn đốt token trên chuỗi Sui

Trang quản lý token Sui của GTokenTool có sẵn chức năng đốt: mở “Quản lý token”, tìm hoặc chọn token rồi chuyển sang tab “Đốt token”là hủy được phần token trong ví, không cần vào trang khác. Việc đốt làm giảm vĩnh viễn tổng cung, toàn bộ quá trình đều ghi lên chuỗi.

Phí dịch vụ nền tảng là **1 SUI / lệnh**, Gas on-chain trả riêng.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Trong ví nên có sẵn ít nhất **2 SUI**: phí dịch vụ 1 SUI, cộng thêm Gas on-chain.
3. Token cần đốt phải nằm trong ví đang kết nối.

## Các bước thao tác

### 1. Mở Quản lý token và kết nối ví

Quản lý token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Kiểm tra ở góc phải trên xem mạng đang là “Mainnet”, nhấp “Kết nối ví”, nên dùng Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Kết nối ví ở góc phải trên"><figcaption><p>Kiểm tra Mainnet ở góc phải trên rồi nhấp “Kết nối ví”</p></figcaption></figure>

### 2. Tìm hoặc chọn token

Nhập địa chỉ token vào “Tìm token”rồi nhấp “Tìm”, hoặc nhấp thẳng token muốn đốt trong “Token của tôi”.

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="Tìm hoặc chọn token"><figcaption><p>Tìm token hoặc chọn từ “Token của tôi”</p></figcaption></figure>

### 3. Chuyển sang “Đốt token”và điền số lượng

Nhấp tab “Đốt token”ở phía trên trang, nhập số token muốn hủy vào ô “Số lượng”.

<figure><img src="../.gitbook/assets/en-sui2-manage-burn.png" alt="Thao tác quản lý token"><figcaption><p>Quản lý token: vùng thao tác của tab tương ứng</p></figcaption></figure>

### 4. Nhấp “Đốt”và xác nhận trong ví

Kiểm tra số lượng rồi nhấp “Đốt”, xác nhận giao dịch trong cửa sổ ví. Trang hiển thị phí 1 SUI.

### 5. Xem kết quả

Giao dịch thành công, trang hiển thị mã giao dịch; nhấp vào mã để mở Suiscan xem kết quả đốt.

## Kết quả và lưu ý

* Trang hiển thị mã giao dịch và tra được trên Suiscan là đốt thành công.
* Đốt sẽ **giảm vĩnh viễn tổng cung, không thể hoàn tác**, hãy xác nhận đúng token và số lượng rồi mới ký.
* Cần giữ quyền của token tương ứng (TreasuryCap) mới đốt được; chỉ đốt được phần đang nằm trong ví hiện tại.
* Phí dịch vụ là **1 SUI / lệnh**, Gas on-chain trả riêng.

## Câu hỏi thường gặp

### Q: Chỗ đốt token nằm ở đâu?

**A:** Mở “Quản lý token”, tìm hoặc chọn token rồi nhấp tab “Đốt token”ở phía trên trang là được.

### Q: Đốt token có hoàn tác được không?

**A:** Không. Việc đốt làm giảm vĩnh viễn nguồn cung, giao dịch xác nhận xong không khôi phục được, hãy kiểm tra kỹ số lượng.

### Q: Vì sao báo không có quyền?

**A:** Đốt cần giữ TreasuryCap của token đó (quyền mint thêm/đốt). Nếu quyền đã chuyển cho địa chỉ khác hoặc đã từ bỏ thì không thao tác tiếp được.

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
