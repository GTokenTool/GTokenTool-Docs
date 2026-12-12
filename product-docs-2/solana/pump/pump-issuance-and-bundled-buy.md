---
description: Tạo token trên Pump.fun và đưa lệnh mua đầu tiên của ví tạo cùng các lệnh mua của ví nhập vào chung một Jito Bundle.
---

# Phát hành PUMP và mua theo bó

Mở “Pump mở bán và mua”, bạn điền thông tin token, tải Logo lên, rồi hoàn tất lệnh mua đầu tiên của ví tạo và (tùy chọn) lệnh mua của nhiều ví nhập trong cùng một Jito Bundle với lúc tạo token pump.fun. Cả bó giao dịch chạy nguyên tử: thành công tất cả hoặc thất bại tất cả. Khi chưa kết nối ví, nút thao tác dưới cùng hiển thị **Connect**; kết nối xong mới hiện “Tạo ngay” và các mức tip.

## Video hướng dẫn

{% embed url="https://youtu.be/RXyiSEgt90o" %}

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)). Nhớ chọn mạng trên thanh trên cùng là **Solana Mainnet**.
2. Trong ví tạo cần đủ SOL cho: lệnh mua đầu tiên theo “Số lượng mua” của ví tạo, phí dịch vụ nền tảng, tip Jito (đặt sau khi kết nối), phí mạng, và tùy chọn “Tạo trước hợp đồng token”(0.08 SOL).
3. Tên token, ký hiệu, mô tả và Logo (khuyến nghị 256×256, png / jpg / jpeg / gif).
4. Nếu bật “Nhập ví phụ để mua trước token”, chuẩn bị thêm các ví nhập và số tiền mua của từng ví; tuyệt đối không dán private key vào chat hay tài liệu.
5. **Phí (lấy theo hiển thị hiện tại trên trang)**: khu phát hành ghi mỗi địa chỉ **0.02 SOL**, do ví tạo trả phí dịch vụ. Hướng dẫn cùng trang còn ghi: VIP là 0.001; bật “Mở bán và di chuyển rồi mua” thì đổi thành giá cố định 0.1 SOL. Mục “giới hạn địa chỉ mỗi lần” trong hướng dẫn ghi Pump tối đa 16 địa chỉ nhập, LetsBonk 12, còn khu phát hành của biểu mẫu ghi “hỗ trợ tối đa 12 địa chỉ”— khi hai chỗ lệch nhau, hãy theo hiển thị thực tế trên trang lúc bạn thao tác.

## Các bước thao tác

### 1. Mở trang Pump mở bán và mua

Mở: [https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

Tiêu đề trang là “Pump mở bán và mua”. Nhấp **Connect** ở góc phải trên để kết nối ví và xác nhận mạng là **Solana Mainnet**. Nút đổi ngôn ngữ đang đặt là tiếng Trung.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-01-full-unconnected.png" alt="Toàn trang Pump mở bán và mua khi chưa kết nối"><figcaption><p>Toàn trang khi chưa kết nối: thấy được thông tin token, biểu tượng token, tùy chọn tính năng, tham số mua của ví khác, hợp đồng token và khu phát hành; nút phát hành là Connect</p></figcaption></figure>

### 2. Điền thông tin token và chọn loại tiền huy động

Trong “Thông tin token”, điền:

* **Tên đầy đủ**
* **Ký hiệu**
* **Số lượng mua (SOL)**: đây là số tiền mua đầu tiên của ví tạo trong giao dịch mở bán. Trang giải thích: mọi token phát hành trên pump đều được thêm thanh khoản, bạn có thể mua trước một phần nhỏ token, hãy đảm bảo ví tạo có đủ số dư.
* **Mô tả**
* **Loại tiền huy động**: SOL hoặc USDC

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-02-token-fields.png" alt="Các ô thông tin token"><figcaption><p>Điền tên đầy đủ, ký hiệu, số lượng mua và chọn loại tiền huy động SOL hoặc USDC</p></figcaption></figure>

### 3. Tải biểu tượng token lên

Trong “Biểu tượng token”, kéo thả hoặc nhấp để tải Logo lên. Kích thước khuyến nghị 256×256 pixel; nhận png, jpg, jpeg, gif. Không tải được thì thử đổi mạng.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-03-logo-upload.png" alt="Khu tải biểu tượng token khi trống"><figcaption><p>Khu tải biểu tượng token: kéo thả hoặc nhấp để tải, khuyến nghị 256×256</p></figcaption></figure>

### 4. Bật các tùy chọn tính năng nếu cần

Trong “Tùy chọn tính năng” có các công tắc (mặc định tắt):

* **Thêm thông tin liên hệ (không bắt buộc)**
* **Chế độ hỗn loạn**
* **Thưởng cho người nắm giữ**
* **Mở bán và di chuyển rồi mua**

Lần đầu dùng nên để ba mục sau ở trạng thái tắt, hiểu rõ phí và yêu cầu mua đầu tiên rồi mới bật. Bật “Thêm thông tin liên hệ” thì điền được các ô website, Telegram, Twitter.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-04-options.png" alt="Các công tắc tùy chọn đều tắt"><figcaption><p>Tùy chọn tính năng: thêm thông tin liên hệ, chế độ hỗn loạn, thưởng cho người nắm giữ, mở bán và di chuyển rồi mua</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-07-contacts-empty.png" alt="Các ô trống sau khi mở thêm thông tin liên hệ"><figcaption><p>Bật “Thêm thông tin liên hệ” thì điền được website, Telegram, Twitter (không bắt buộc)</p></figcaption></figure>

### 5. (Tùy chọn) Nhập ví phụ để mua trước token

Trong “Thiết lập tham số mua của ví khác”, bật “Nhập ví phụ để mua trước token”, thêm các ví nhập và điền số tiền mua của từng ví theo hướng dẫn trên trang. Phí dịch vụ do ví tạo trả.

{% hint style="warning" %}
Private key nhập vào chỉ dùng để ký ngay trên trình duyệt, tại máy bạn. Đừng gửi private key cho bất kỳ ai, cũng đừng để lộ trong ảnh chụp hay chat. Số tiền mua của mỗi ví nhập đừng dùng hết số dư, phải chừa lại phí mạng.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-05-import-wallets-off.png" alt="Công tắc nhập ví phụ để mua trước token đang tắt"><figcaption><p>Khu tham số khi “Nhập ví phụ để mua trước token” đang tắt; cần thì mở ra và nhập theo hướng dẫn trên trang</p></figcaption></figure>

### 6. Kiểm tra phí, tùy chọn hợp đồng token rồi tạo sau khi kết nối

Trong “Hợp đồng token” có thể chọn “Tạo trước hợp đồng token (0.08 SOL)”. Khu phát hành ghi rõ: hỗ trợ tối đa 12 địa chỉ, toàn bộ phí dịch vụ do ví tạo trả; phí 0.02 SOL mỗi địa chỉ.

Khi chưa kết nối, nút phát hành là **Connect**. Kết nối ví xong, chọn mức tip theo mục “Làm thế nào” trên trang (ví dụ trong hướng dẫn: 0.0001 / 0.0003 / 0.0008 hoặc tự nhập), kiểm tra toàn bộ cấu hình rồi nhấp “Tạo ngay” và xác nhận ký trong ví. Hộp kết quả sẽ hiển thị địa chỉ hợp đồng và các thông tin khác (bài này không đăng ảnh kết quả đã ký).

Giới hạn địa chỉ trong hướng dẫn cùng trang có thể lệch với dòng “hỗ trợ tối đa 12 địa chỉ” trên biểu mẫu; hãy theo đúng nội dung hiển thị trên trang trước khi bạn gửi.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-06-tip-and-fee.png" alt="Phí ở khu phát hành và hướng dẫn trong trang"><figcaption><p>Giải thích phí ở khu phát hành, cùng phần giới hạn địa chỉ và phí dịch vụ trong hướng dẫn “cách mua theo bó trên pump.fun” cùng trang</p></figcaption></figure>

## Kết quả và lưu ý

* Việc tạo token và mua được gửi dưới dạng một Jito Bundle: cả bó thành công hoặc cả bó thất bại. Hướng dẫn ghi rõ nếu không lên chuỗi thì phí tạo, phí mua, phí dịch vụ và tip đều không phát sinh.
* Lưu lại địa chỉ hợp đồng token trong kết quả để đối chiếu trên Solscan hoặc Pump.fun.
* Metadata đã từ bỏ quyền hoặc bị ghi cứng (tên, ký hiệu...) rất khó sửa sau khi tạo, hãy kiểm tra lại trước khi gửi.
* “Chế độ hỗn loạn”, “Thưởng cho người nắm giữ” và “Mở bán và di chuyển rồi mua” sẽ thay đổi phí và yêu cầu mua đầu tiên, đọc kỹ giải thích trên trang trước khi bật.

## Câu hỏi thường gặp

### Q: Các ví khác có mua cùng lúc không?

**A:** Có. Việc tạo token, lệnh mua đầu tiên của ví tạo, phí dịch vụ và tip đều được gửi trong cùng một bundle; nhóm lệnh mua của các ví nhập gửi ngay sau đó. Trang cho biết bundle được gửi đồng thời đến nhiều Jito block engine.

### Q: Một lần mở bán mang được tối đa bao nhiêu địa chỉ?

**A:** Khu phát hành của biểu mẫu ghi “hỗ trợ tối đa 12 địa chỉ”. Hướng dẫn cùng trang ghi Pump tối đa 16 địa chỉ nhập, LetsBonk 12. Hãy theo hiển thị trên trang lúc bạn thao tác và đừng vượt mức bạn thấy.

### Q: Phí dịch vụ tính thế nào, ai trả?

**A:** Khu phát hành hiển thị 0.02 SOL mỗi địa chỉ, do ví tạo trả. FAQ cùng trang còn ghi VIP 0.001; bật “Mở bán và di chuyển rồi mua” thì đổi thành giá cố định 0.1 SOL; tạo hợp đồng trước thu thêm 0.08 SOL.

### Q: “Số lượng mua” khi tạo là gì?

**A:** Đó là số tiền mua đầu tiên của ví tạo. Số dư ví tạo phải đủ cho khoản mua đầu, phí dịch vụ, tip Jito và phí mạng.

### Q: Cả bó thất bại có bị trừ phí không?

**A:** Theo hướng dẫn trên trang, bundle chạy nguyên tử: không lên chuỗi thì phí tạo, phí mua, phí dịch vụ và tip đều không phát sinh.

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
