---
description: "Hội viên vốn hóa: mở trên BNB Chain; sau khi mở, bot vốn hóa có hạn mức cao hơn, phí thấp hơn trên các chuỗi."
---

# Hội viên vốn hóa (chỉ BNB)

Trạng thái hội viên ghi on-chain trên BNB Chain: đổi thiết bị, đổi trình duyệt vẫn theo ví. Sau khi mở, [bot vốn hóa](market-cap-robot.md) có hạn mức cao hơn, phí mỗi lệnh thấp hơn, dùng node công cộng không thu theo lệnh.

Trang này chỉ xử lý mở và tra cứu; bot nằm ở trang “Bot vốn hóa”. Hội viên chỉ mở trên BNB Chain, phí do ví đang kết nối trả trực tiếp cho hợp đồng, không qua backend.

## Chuẩn bị

1. Ví trình duyệt: MetaMask hoặc ví EVM bất kỳ, chuyển sang BNB Chain. Cách cài xem [Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Phí mở: giá đọc thời gian thực từ hợp đồng, hiện hội viên tháng 0.6 BNB (theo hiển thị trên trang), ví đang kết nối trả.
3. Địa chỉ cần mở: mặc định ví hiện tại, có thể điền địa chỉ người khác để mở hộ.
4. Địa chỉ người giới thiệu (không bắt buộc): điền địa chỉ hợp lệ, sau khi mở hai bên mỗi bên nhận 20% thời gian; cũng có thể dùng link mời.

## Các bước thao tác

### 1. Kết nối ví và xác nhận BNB Chain

Mở [Hội viên vốn hóa](https://www.gtokentool.com/bot?chainId=56), kết nối ví trên BNB Chain. Trang hiển thị “Thời gian hết hạn”và “Trạng thái giao dịch”, địa chỉ ví mặc định là ví hiện tại.

<figure><img src="../.gitbook/assets/en-vip-form-2026-12.png" alt=""><figcaption><p>Kết nối ví rồi điền địa chỉ cần mở</p></figcaption></figure>

### 2. Chọn loại mở

Trong “Loại mở”chọn hội viên tháng; “Giá phí”bên phải đọc thời gian thực từ hợp đồng.

<figure><img src="../.gitbook/assets/en-vip-type-2026-12.png" alt=""><figcaption><p>Chọn loại mở, giá đọc thời gian thực</p></figcaption></figure>

### 3. Tùy chọn: điền người giới thiệu hoặc dùng link mời

Điền địa chỉ người giới thiệu hợp lệ, sau khi mở bạn và người giới thiệu mỗi bên nhận 20% thời gian. “Link mời của tôi”cuối trang tự sinh sau khi kết nối ví; gửi link đi, người mở sẽ tự điền bạn làm người giới thiệu.

<figure><img src="../.gitbook/assets/en-vip-invite-2026-12.png" alt=""><figcaption><p>Kết nối ví xong sinh link mời của mình</p></figcaption></figure>

### 4. Kiểm tra giá và mở

Xác nhận địa chỉ ví và giá đúng, nhấp “Mở hội viên”, ký và thanh toán trong ví. Mở xong dùng “Tra thời gian hết hạn hội viên”để xem; cuối trang hiển thị địa chỉ cấp dưới và thời hạn từng người.

## Kết quả và lưu ý

* Trạng thái hội viên ghi on-chain BNB Chain, đổi thiết bị hay trình duyệt đều đọc được.
* Chỉ mở trên BNB Chain; mở xong bot vốn hóa trên chuỗi EVM khác cũng dùng node công cộng, không thu theo lệnh.
* Phí do ví đang kết nối trả; điền địa chỉ người khác là mở hộ.
* Thưởng giới thiệu là mỗi bên 20% thời gian; địa chỉ người giới thiệu phải hợp lệ.
* Trang này chỉ mở và tra cứu; chạy bot xem [Bot vốn hóa](market-cap-robot.md).

## Câu hỏi thường gặp

### Q: Không mở hội viên dùng bot được không?

**A:** Chạy được, nhưng hạn mức thấp hơn, phí mỗi lệnh cao hơn. Hội viên chủ yếu mua hạn mức và chi phí mỗi lệnh thấp hơn.

### Q: Trạng thái hội viên ghi ở đâu?

**A:** Ghi on-chain BNB Chain; bot đọc thông tin hội viên cũng chỉ đọc BNB Chain.

### Q: Đổi trình duyệt có phải mở lại không?

**A:** Không. Hội viên trên chuỗi, kết nối cùng ví là đọc được, không liên quan trình duyệt.

### Q: Mở hộ người khác được không?

**A:** Được. Điền địa chỉ ví của họ, phí vẫn do ví đang kết nối trả.
