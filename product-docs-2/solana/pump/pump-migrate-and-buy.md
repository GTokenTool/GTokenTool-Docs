---
description: Mua trước trên bonding curve của pump.fun, rồi di chuyển sang PumpSwap và tiếp tục mua từ pool mới trong cùng một Jito Bundle.
---

# Di chuyển và mua Pump

“Pump di chuyển và mua”mua trước trên bonding curve đã hoàn tất của pump.fun, rồi kích hoạt di chuyển sang PumpSwap và tiếp tục mua từ pool mới trong cùng một Jito Bundle. Bonding curve và pool sau di chuyển dùng hai bảng ví riêng. Khung cảnh báo màu vàng ghi rõ giới hạn địa chỉ và bên trả phí. Khi chưa kết nối, thao tác chính là **Connect**, chưa xuất hiện nút “Kết quả mô phỏng giao dịch” hay “Mua theo bó”(hai cụm này chỉ có trong khung vàng và hướng dẫn). Phí cuối trang **0.005 SOL** (đơn giá); hướng dẫn ghi phí dịch vụ tính theo tổng số ví, do ví sau di chuyển đầu tiên trả một lần. Biểu mẫu trống không có ô chọn DEX / PumpFun.

## Chuẩn bị

1. Máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. Địa chỉ hợp đồng token đang còn trên bonding curve và chuẩn bị di chuyển.
3. Các ví mua trên bonding curve và ví mua sau di chuyển, cùng số tiền mua của từng ví; ví sau di chuyển đầu tiên phải trả được tip Jito và phí dịch vụ, đồng thời ký kích hoạt di chuyển.
4. **Phí và giới hạn**:
   * Nguyên văn khung vàng: tối đa **12** ví trên bonding curve; giới hạn ví sau di chuyển giảm dần theo số ví bonding curve (bonding curve 1–4 / 5–8 / 9–12 ví thì tương ứng **6 / 4 / 2** ví). Tip Jito và phí dịch vụ **0.005 SOL / ví** đều do **ví sau di chuyển đầu tiên** trả; mỗi ví vẫn tự chuẩn bị tiền mua và phí mạng.
   * Nguyên văn hướng dẫn: phí dịch vụ **0.005 SOL × tổng số ví (bonding curve + sau di chuyển, VIP 0.001)**, do ví sau di chuyển đầu tiên trả một lần trong giao dịch di chuyển; mục Fee ở cuối trang chỉ là đơn giá.
   * Các mức tip ưu tiên **0.0001 / 0.0003 / 0.0008** SOL.

## Các bước thao tác

### 1. Mở trang Pump di chuyển và mua

Mở: [https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)

Tiêu đề trang là “Pump di chuyển và mua”. Khi chưa kết nối sẽ thấy **Connect**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="Toàn trang di chuyển và mua khi chưa kết nối"><figcaption><p>Toàn trang khi chưa kết nối: token cần mua, ví bonding curve / sau di chuyển, tip tăng tốc và khung cảnh báo vàng; thao tác chính là Connect</p></figcaption></figure>

### 2. Nhập token cần mua

Trong “01 Token cần mua”, điền địa chỉ token. Biểu mẫu trống của trang không có ô chọn DEX / PumpFun (công cụ chỉ dành cho Pump).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="Ô token cần mua đang trống"><figcaption><p>Điền token cần di chuyển và mua; không có ô chọn DEX</p></figcaption></figure>

### 3. Cấu hình ví mua trên bonding curve

Trong “02 Thiết lập ví mua trên bonding curve”, nhấp “Nhập ví”và điền số lượng mua. Trạng thái trống: chưa nhập ví nào, nhấp “Nhập ví”để thêm. Cũng có thể dùng làm mới, xóa tất cả, chuyển khoản, thu gom.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="Bảng ví mua trên bonding curve đang trống"><figcaption><p>Khi danh sách ví bonding curve trống, nhập ví và điền số lượng mua; giới hạn xem ở khung vàng</p></figcaption></figure>

### 4. Cấu hình ví mua sau di chuyển

Trong “03 Thiết lập ví mua sau di chuyển”, cũng nhập ví và điền số lượng mua. Ví sau di chuyển đầu tiên sẽ trả phí dịch vụ, tip Jito và ký kích hoạt di chuyển.

{% hint style="warning" %}
Hãy đảm bảo ví sau di chuyển đầu tiên đủ SOL. Private key chỉ nhập ở trang chính thức, đừng gửi cho người khác.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="Bảng ví mua sau di chuyển đang trống"><figcaption><p>Danh sách ví sau di chuyển; ví đầu tiên gánh phí dịch vụ, tip và kích hoạt di chuyển</p></figcaption></figure>

### 5. Đọc khung cảnh báo và đặt tip

Trong “04 Tip tăng tốc”, chọn mức. Hãy đọc hết khung cảnh báo vàng (ý chính nguyên văn): lệnh mua trên bonding curve, di chuyển và lệnh mua sau di chuyển được ký vào cùng một Jito Bundle, chạy theo đúng thứ tự đó, cả bó cùng lên chuỗi hoặc cùng thất bại; bonding curve tối đa 12 ví; ví sau di chuyển là 6/4/2 tùy số ví bonding curve; tip Jito và phí dịch vụ 0.005 SOL/ví do ví sau di chuyển đầu tiên trả; “Kết quả mô phỏng giao dịch”chỉ mô phỏng cả bó, không phát giao dịch ra mạng.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="Tip tăng tốc và khung cảnh báo vàng"><figcaption><p>Các mức tip ưu tiên cùng khung vàng ghi giới hạn địa chỉ và bên trả phí</p></figcaption></figure>

### 6. Kết nối rồi mô phỏng và mua theo bó

Khi chưa kết nối, thao tác chính của biểu mẫu là **Connect** chưa bấm, không hiển thị “Kết quả mô phỏng giao dịch”hay “Mua theo bó”. Mục “Làm thế nào”trong hướng dẫn ghi: trước tiên bấm “Kết quả mô phỏng giao dịch”để mô phỏng cả bó trên mainnet (không phát giao dịch), xác nhận ổn rồi mới bấm “Mua theo bó”. Kết nối ví xong, hãy thao tác theo đúng nút xuất hiện trên màn hình và xác nhận trong ví. Phí cuối trang hiển thị **0.005 SOL** (đơn giá).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="Connect và phí khi chưa kết nối"><figcaption><p>Chưa kết nối chỉ thấy Connect và phí 0.005 SOL; nút mô phỏng / mua theo bó thao tác theo hiển thị sau khi kết nối</p></figcaption></figure>

## Kết quả và lưu ý

* Mua trên bonding curve → di chuyển → mua sau di chuyển nằm trong cùng một Bundle, tất cả cùng thành công hoặc cùng thất bại.
* Giới hạn địa chỉ và bên trả phí lấy theo khung vàng; Fee ở cuối trang là đơn giá, tổng tiền ước tính theo công thức trong hướng dẫn.
* Khi chưa kết nối sẽ không có nút “Kết quả mô phỏng giao dịch”hay “Mua theo bó”.
* Bài này không đăng ảnh kết quả đã ký hay đã gửi.

## Câu hỏi thường gặp

### Q: Bonding curve và pool sau di chuyển nhận tối đa bao nhiêu ví?

**A:** Khung vàng: bonding curve tối đa 12; ví sau di chuyển là 6 / 4 / 2 tương ứng khi bonding curve có 1–4 / 5–8 / 9–12 ví.

### Q: Phí dịch vụ ai trả, tính thế nào?

**A:** Khung vàng: tip Jito và phí dịch vụ 0.005 SOL/ví do ví sau di chuyển đầu tiên trả. Hướng dẫn: 0.005 SOL × tổng số ví (bonding curve + sau di chuyển, VIP 0.001), trả một lần trong giao dịch di chuyển; Fee ở cuối trang là đơn giá.

### Q: Vì sao không thấy “Kết quả mô phỏng giao dịch”?

**A:** Chưa kết nối ví thì biểu mẫu chỉ hiện Connect. Phần mô phỏng và mua theo bó chỉ có trong khung vàng/hướng dẫn; kết nối xong hãy thao tác theo đúng nút trên trang.

### Q: Có chọn DEX không?

**A:** Biểu mẫu trống không có ô chọn DEX / PumpFun.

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
