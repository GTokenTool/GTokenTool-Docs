---
description: "Khóa SPL / Token-2022 hoặc LP trên Solana đến thời điểm chỉ định; phí tạo 0.02 SOL, khi đáo hạn nhận 0.0001 SOL."
---

# Hướng dẫn tạo khóa

Công cụ **tạo khóa** của GTokenTool chuyển một lượng SPL hoặc Token-2022 (kể cả LP) vào tài khoản khóa riêng, đến đúng thời điểm mở khóa bạn đặt. Trong thời gian khóa không thể nhận trước; đây là **khóa thời gian**, không bảo vệ giá.

Phí dịch vụ nền tảng: **tạo 0.02 SOL / lệnh** (trên trang ghi: `Phí: 0.02 SOL`), cộng phí mạng và rent tài khoản khóa. Khi đáo hạn, nhận ở **quản lý khóa** sẽ thu thêm **0.0001 SOL** + phí mạng.

{% hint style="info" %}
Cây tài liệu hiện chỉ có một trang “Hướng dẫn tạo khóa”. Bài này viết rõ cả hai bước **tạo khóa** và **quản lý khóa**; lối vào quản lý khóa: https://sol.gtokentool.com/zh-CN/locks/managementLock
{% endhint %}

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), mạng **Solana Mainnet**.
2. Trong ví có token hoặc LP cần khóa, để dư **0.02 SOL** + rent + phí mạng.
3. Nghĩ trước tên khóa (sẽ ghi vào metadata on-chain) và **ngày giờ** mở khóa trong tương lai (hiển thị theo giờ địa phương của trình duyệt).
4. Chấp nhận được điều này: trước khi đáo hạn **không** hủy, rút ngắn hay nhận trước; mở khóa là **mở một lần toàn bộ**, không nhả dần theo ngày.

## Các bước thao tác

### A. Tạo khóa

### 1. Mở trang tạo khóa và kết nối ví

Mở trang: [https://sol.gtokentool.com/zh-CN/locks/createLock](https://sol.gtokentool.com/zh-CN/locks/createLock)

Ở góc phải trên, xác nhận đúng ngôn ngữ hiển thị và **Solana Mainnet**, bấm “Connect”.

<figure><img src="../../.gitbook/assets/en-solliq-lock-create.png" alt="Biểu mẫu tạo khóa khi chưa có dữ liệu"><figcaption><p>Tạo khóa (chưa kết nối / phí: 0.02 SOL)</p></figcaption></figure>

### 2. Chọn token hoặc LP

Trong “Token hoặc LP”chọn từ danh sách, hoặc dán thẳng địa chỉ mint. Kiểm tra số dư khả dụng rồi mới điền số lượng.

### 3. Điền tên khóa, số lượng khóa và ngày mở khóa

* **Tên khóa**: để sau này dễ nhận ra trong quản lý khóa và bản ghi on-chain.
* **Số lượng khóa**: điền theo số token; dùng nút nhanh **25% / 50% / 75% / 100%**, đừng vượt số dư.
* **Ngày mở khóa**: chọn ngày giờ trong tương lai; trước khi đáo hạn không nhận được.

{% hint style="warning" %}
Kiểm tra kỹ thời điểm mở khóa theo múi giờ trên máy bạn. Không thể rút ngắn hay hủy khóa; trước khi thao tác hãy xem lại số lượng và loại tài sản (token hay LP).
{% endhint %}

### 4. Ký triển khai

Xác nhận dòng phí **Phí: 0.02 SOL** rồi gửi, thanh toán phí dịch vụ, phí mạng và rent trong ví. Token/LP được chuyển vào tài khoản khóa. Lưu chữ ký giao dịch.

### B. Quản lý khóa (nhận khi đáo hạn)

### 5. Mở quản lý khóa và kết nối **đúng** ví đã tạo

Mở trang: [https://sol.gtokentool.com/zh-CN/locks/managementLock](https://sol.gtokentool.com/zh-CN/locks/managementLock)

<figure><img src="../../.gitbook/assets/en-solliq-lock-manage.png" alt="Danh sách quản lý khóa khi chưa có dữ liệu"><figcaption><p>Quản lý khóa (hãy kết nối ví / phí: miễn phí)</p></figcaption></figure>

Đổi sang ví khác sẽ không thấy cùng danh sách bản ghi. Xem và lọc **miễn phí**; trạng thái thường là đang khóa / có thể nhận / đã nhận.

### 6. Tìm khoản khóa cần xử lý

Có thể tìm theo địa chỉ token hoặc LP, lọc theo khóa token, khóa LP và trạng thái. Kiểm tra số lượng khóa và ngày mở khóa; chỉ khi hiện “Có thể nhận”mới nhận được — đáo hạn không tự chuyển tài sản về ví.

### 7. Nhận sau khi đáo hạn

Bấm nhận và xác nhận trong ví. Giao dịch nhận thu **0.0001 SOL** + phí mạng. Tài sản về ví nhận ứng với khóa đó; lưu chữ ký mới và làm mới danh sách để xác nhận trạng thái đã chuyển thành đã nhận.

## Kết quả và lưu ý

* Có thể khóa: mọi SPL / Token-2022 trong ví, **kể cả LP** (khóa LP chứng minh không thể rút pool trước khi đáo hạn).
* Quy tắc mở khóa: mở một lần kiểu vách đá, không phải nhả tuyến tính.
* Giao dịch thất bại không thu phí tạo (lấy theo trang và kết quả on-chain).
* Nếu mục đích là từ bỏ vĩnh viễn quyền rút pool chứ không phải mở khóa theo hẹn, hãy dùng [đốt thanh khoản](../liquidity-management/burn-liquidity.md).

## Câu hỏi thường gặp

### Q: Trước khi đáo hạn có lấy lại được không?

**A:** Không. Cũng không hủy hay rút ngắn thời gian khóa được.

### Q: Mở khóa có nhả theo từng đợt không?

**A:** Không. Đến thời điểm là mở toàn bộ trong một lần.

### Q: Có khóa được LP không?

**A:** Được. LP khóa theo quy trình SPL thông thường.

### Q: Phí bao nhiêu?

**A:** Tạo **0.02 SOL** + rent và phí mạng; nhận **0.0001 SOL** + phí mạng.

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
