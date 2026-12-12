---
description: Hiểu các loại địa chỉ on-chain thường gặp trên Solana, và dùng trình duyệt khối/công cụ để đối chiếu mint, ATA, pool và chữ ký giao dịch.
hidden: true
---

# Ánh xạ địa chỉ on-chain Solana

Khi phát hành token, thêm pool hay khóa trên Solana, bạn sẽ gặp nhiều loại “địa chỉ”: địa chỉ ví, mint của token, tài khoản token liên kết (ATA), pool thanh khoản, Market ID, chữ ký giao dịch... Nắm rõ quan hệ ánh xạ sẽ giúp tránh chuyển nhầm tài khoản hay tìm nhầm pool.

## Video hướng dẫn

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## Chuẩn bị

1. Mở [Solscan](https://solscan.io) hoặc [Solana Explorer](https://explorer.solana.com) trên trình duyệt.
2. Chuẩn bị sẵn chuỗi cần đối chiếu (sao chép từ cửa sổ thành công của GTokenTool hoặc từ hoạt động trong ví).
3. Chọn mạng **Mainnet**.

## Các bước thao tác

### 1. Phân biệt các loại địa chỉ thường gặp

| Loại                 | Là gì              | Dùng để                                 |
| ------------------ | ---------------- | ------------------------------------ |
| Địa chỉ ví               | Tài khoản người dùng             | Nhận tiền, kết nối DApp                           |
| Mint               | Mã định danh “hợp đồng”của token         | Kết quả phát hành, chọn token khi thêm pool                            |
| ATA                | Tài khoản token của một mint dưới một ví | Nắm giữ, thu hồi rent                              |
| Pool / AMM ID        | Tài khoản pool thanh khoản           | Giao dịch, rút pool, đốt                             |
| OpenBook Market ID | Thị trường sổ lệnh (nếu vẫn còn xuất hiện)      | AMM chính thức bản cũ; tạo pool bằng AMM V4 của GTokenTool thường tự tạo sẵn |
| Chữ ký giao dịch (signature)   | ID của một giao dịch         | Tra chi tiết trên trình duyệt khối                              |

### 2. Dán vào trình duyệt khối để tra

Dán địa chỉ hoặc chữ ký vào ô tìm kiếm của Solscan:

* Trang Mint cho xem tổng cung, các quyền và danh sách người nắm giữ.
* Trang giao dịch cho xem danh sách lệnh và các tài khoản nội bộ (thường tìm được thị trường hoặc tài khoản pool mới tạo).
* Trang tài khoản cho xem số dư token và owner.

### 3. Đối chiếu với các trang GTokenTool

* Phát hành token thành công → lưu lại **mint**.
* CreatePool thành công → lưu lại **địa chỉ pool / LP** (nếu chi tiết giao dịch có tài khoản Market thì lưu luôn).
* Khóa → đối chiếu tài khoản khóa trong phần quản lý khóa và chi tiết giao dịch.
* Các công cụ thu hồi rent, di chuyển tài sản... thao tác trên **ATA / tài khoản token**, không phải trên mint.

### 4. Trợ lý ví cục bộ (tùy chọn)

Nếu dùng [Trợ lý ví cục bộ](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant), chỉ lưu private key đã mã hóa trên thiết bị tin cậy để nhiều công cụ gọi tới; vẫn phải tự sao lưu.

## Kết quả và lưu ý

* Địa chỉ Solana ở dạng Base58, thường dài khoảng 32–44 ký tự; **đổi một ký tự vẫn có thể “trông giống”địa chỉ hợp lệ nhưng không lấy lại được tiền**, nên trước khi chuyển phải đối chiếu đầy đủ. Chi tiết xem [Lưu ý khi dùng địa chỉ Solana](../solana-basic-knowledge/precautions-for-using-solana-addresses.md).
* Đừng tùy tiện chuyển token vào “địa chỉ pool”để nạp tiền; thêm pool phải đi qua lệnh thêm pool của nền tảng/công cụ.

## Câu hỏi thường gặp

### Q: Sao lối vào trong video khác hiện tại?

**A:** Sau khi sản phẩm đổi mới, một số công cụ đã được gộp lại (ví dụ tạo pool gom về CreatePool). Hãy lấy URL hiện tại và bảng trong trang này làm chuẩn, video chỉ để tham khảo khái niệm.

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
