---
description: Nhập địa chỉ hợp đồng của token có sẵn, công cụ tự đọc thông tin, bạn sửa lại rồi tạo token mới độc lập trong một cú nhấp.
---

# Nhân bản token Solana

Công cụ nhân bản token của GTokenTool đọc thông số của một token Solana đang có (tên, ký hiệu, độ chính xác, tổng cung, mô tả, Logo...) và tự điền vào biểu mẫu tạo token. Bạn sửa trên cơ sở đó rồi tạo token mới trong một cú nhấp, không cần viết code và tránh được lỗi khi điền tay từng mục.

Token nhân bản là một token hoàn toàn mới và độc lập, địa chỉ hợp đồng khác token gốc, hai bên không có liên hệ nào trên chuỗi. Phù hợp với dự án và nhà phát triển cần nhanh chóng phát hành token cùng loại, làm bản thử nghiệm hoặc kiểm thử.

## Video hướng dẫn

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## Chuẩn bị

1. Một máy tính hoặc điện thoại.
2. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Phí dịch vụ nền tảng là 0.05 SOL. Cộng thêm tiền thuê tài khoản, phí mạng và các khoản linh tinh, ví thực tế cần chuẩn bị nhiều hơn 0.05 SOL, có thể khoảng 0.15 SOL; con số cụ thể lấy theo hiển thị trước khi gửi trên trang.
4. Địa chỉ hợp đồng của token cần nhân bản (một địa chỉ token Solana hợp lệ).
5. Kết nối mạng ổn định. Nếu thao tác bị lỗi, nên đổi sang mạng ổn định hơn hoặc bật chế độ VPN toàn cục.

## Các bước thao tác

### 1. Kết nối ví

Mở trang nhân bản token: [https://sol.gtokentool.com/zh-CN/Token/cloneToken](https://sol.gtokentool.com/zh-CN/Token/cloneToken)

Góc phải trên của trang có thể đổi ngôn ngữ. Chọn nút mạng **Main**, sau đó nhấp kết nối ví và xác nhận trong ví. Ảnh dưới minh họa bằng testnet; thao tác thật thì chọn Main.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-19.png" alt=""><figcaption><p>Kết nối ví và chọn mạng</p></figcaption></figure>

### 2. Nhập địa chỉ hợp đồng token cần nhân bản

Dán địa chỉ hợp đồng token cần nhân bản vào ô nhập.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-56.png" alt=""><figcaption><p>Nhập địa chỉ token</p></figcaption></figure>

Chưa biết địa chỉ hợp đồng thì có thể tìm trên các nền tảng giá hoặc trên chuỗi. Dưới đây là vị trí địa chỉ hợp đồng trên vài nền tảng thường dùng:

AVE ([https://ave.ai](https://ave.ai)):

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>Trang AVE</p></figcaption></figure>

Dexscreener ([https://dexscreener.com](https://dexscreener.com)):

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>Trang Dexscreener</p></figcaption></figure>

GMGN ([https://gmgn.ai](https://gmgn.ai)):

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>Trang GMGN</p></figcaption></figure>

PUMP ([https://pump.fun](https://pump.fun)):

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>Trang PUMP</p></figcaption></figure>

### 3. Xem thông tin token đã đọc được

Nhập địa chỉ xong, công cụ sẽ đọc thông tin token gốc và tự điền vào biểu mẫu, gồm tên đầy đủ, ký hiệu, độ chính xác, tổng cung, mô tả và Logo. Hãy kiểm tra kết quả đọc được trước, xác nhận đúng là token bạn muốn nhân bản.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Xem thông tin token</p></figcaption></figure>

### 4. Sửa thông tin nhân bản và cấu hình quyền

Sửa từng mục theo nhu cầu, ví dụ đổi tên đầy đủ hoặc tải Logo mới (kích thước khuyến nghị 1000×1000 pixel, nhận png, jpg, gif; không tải được ảnh thì đổi mạng). Mục nào không cần đổi thì giữ nguyên.

Sau đó trong phần cấu hình quyền, quyết định có từ bỏ quyền cập nhật, đóng băng, mint thêm hay không. Ý nghĩa từng quyền giống như khi tạo token thường, xem mục "Thiết lập tùy chọn nâng cao" trong [Tạo token Solana một cú nhấp](token-creation.md).

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Sửa thông tin token</p></figcaption></figure>

### 5. Gửi và hoàn tất nhân bản

Kiểm tra thông tin khớp rồi gửi. Khi ví bật cửa sổ xác nhận giao dịch, nhấp "`Confirm`". Xong, trang sẽ bật hộp thoại hiển thị địa chỉ token mới.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>Xác nhận trong ví</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>Hiển thị địa chỉ hợp đồng token</p></figcaption></figure>

## Kết quả và lưu ý

* Hộp thoại hiện địa chỉ token mới, và tìm được token đó ở trang "Quản lý token" là đã nhân bản xong.
* Địa chỉ hợp đồng của token mới khác token gốc, là một token hoàn toàn độc lập.
* Đã từ bỏ quyền là không khôi phục được, hãy xác nhận cấu hình quyền trước khi gửi.

## Câu hỏi thường gặp

### Q: Token nhân bản có trùng địa chỉ hợp đồng (CA) với token gốc không?

**A:** Không. Trên Solana, địa chỉ hợp đồng (Mint Address) của mỗi token được sinh từ một cặp khóa riêng nên luôn duy nhất. Dù metadata giống hệt, token mới vẫn có địa chỉ hợp đồng hoàn toàn mới; nó là một dự án độc lập, không có liên hệ tài sản nào với token gốc trên chuỗi.

### Q: Nhân bản token tốn bao nhiêu phí?

**A:** Cách tính phí giống tạo token thường: phí dịch vụ nền tảng 0.05 SOL. Ngoài ra còn phải trả một ít phí mạng Solana và tiền thuê tài khoản, nên ví thực tế cần chuẩn bị nhiều hơn 0.05 SOL; con số cụ thể lấy theo hiển thị trước khi gửi trên trang.

### Q: Có nhân bản được token Token-2022 không?

**A:** Được. Công cụ nhân bản chủ yếu sao chép metadata của token SPL, token Token-2022 cũng được hỗ trợ.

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
