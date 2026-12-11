---
description: Dùng nhiều ví để bán theo bó vị thế pump.fun trong cùng một block.
---

# Bán Pump một cú nhấp

「Bán hàng loạt nhiều ví」đưa lệnh bán của tối đa khoảng 34 địa chỉ vào một lần chạy theo bó, giúp việc xả hàng tập trung trong một block. Trang hiển thị phí dịch vụ **0.005 SOL** mỗi ví (hội viên 0.001 SOL). Về việc ai trả tip Jito / tip ưu tiên, phần phí trong biểu mẫu và phần giới thiệu/hướng dẫn ở đầu trang không hoàn toàn khớp nhau; hãy theo hiển thị trên trang trước khi bạn gửi (xem các bước và câu hỏi thường gặp bên dưới).

## Video hướng dẫn

{% embed url="https://youtu.be/-DFzeK39Wek" %}

## Chuẩn bị

1. Máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Địa chỉ hợp đồng của token cần bán, cùng các ví đang giữ token đó.
3. Mỗi ví tham gia bán cần chừa một ít SOL để trả phí mạng; phí dịch vụ theo trang hiển thị được trừ một lần từ ví đầu tiên.
4. **Phí (lấy theo hiển thị hiện tại trên trang)**: phí dịch vụ **0.005 SOL** mỗi ví (hội viên 0.001 SOL); các mức tip ưu tiên mặc định **0.0001** / nhanh **0.0003** / cực nhanh **0.0008** SOL, cũng có thể tự nhập. Hướng dẫn ghi giới hạn tối đa **34** địa chỉ mỗi lần.

## Các bước thao tác

### 1. Mở trang bán hàng loạt nhiều ví

Mở: [https://sol.gtokentool.com/zh-CN/pump/pumpSell](https://sol.gtokentool.com/zh-CN/pump/pumpSell)

Tiêu đề trang là 「Bán hàng loạt nhiều ví」. Nhấp **Connect** để kết nối ví và xác nhận **Solana Mainnet**. Trang này không có ô chọn DEX / loại pool; các nhãn PUMP / SEL trên thanh trên cùng chỉ là nhãn tĩnh.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-01-full.png" alt="Toàn trang bán hàng loạt nhiều ví khi chưa kết nối"><figcaption><p>Toàn trang khi chưa kết nối: địa chỉ token, danh sách ví và tip tăng tốc; nút thao tác là Connect</p></figcaption></figure>

### 2. Nhập địa chỉ token

Trong 「01 Địa chỉ token」, điền token cần bán theo gợi ý 「Chọn hoặc nhập địa chỉ token」.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-02-token-empty.png" alt="Ô địa chỉ token đang trống"><figcaption><p>Chọn hoặc nhập token cần bán vào ô địa chỉ token</p></figcaption></figure>

### 3. Nhập ví bán

Trong 「02 Danh sách ví」, nhấp 「Nhập ví」. Ngoài ra còn có 「Làm mới ví」, 「Xóa tất cả」, 「Chuyển khoản」, 「Thu gom」. Trạng thái trống sẽ gợi ý: chưa nhập ví nào, nhấp 「Nhập ví」 để thêm. Các cột của bảng gồm: #, địa chỉ, số dư SOL, thao tác.

{% hint style="warning" %}
Chỉ nhập ví ở đúng mục nhập trên trang chính thức, đừng gửi private key cho người khác hay dán vào chat. Nhập xong nên nhấp 「Làm mới ví」 để đối chiếu số dư rồi mới làm tiếp.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-03-wallets-empty.png" alt="Danh sách ví đang trống"><figcaption><p>Khi danh sách ví trống, nhấp 「Nhập ví」 để thêm; có thể dùng làm mới ví, xóa tất cả, chuyển khoản, thu gom</p></figcaption></figure>

### 4. Kiểm tra phí và đặt tip ưu tiên

Phần phí trong danh sách ví ghi rõ:

* Phí dịch vụ: 0.005 SOL mỗi ví (hội viên 0.001 SOL), phí dịch vụ của tất cả ví được trừ một lần từ **ví đầu tiên**.
* Tip ưu tiên: mỗi lần gửi chỉ trừ một lần, không phụ thuộc số ví; phần giải thích cũng ghi trừ từ **ví đầu tiên**.
* Phí mạng: trừ riêng cho từng giao dịch, ví nào gửi giao dịch đó thì ví đó trả.

Trong 「03 Tip tăng tốc」, chọn **mặc định 0.0001** / **nhanh 0.0003** / **cực nhanh 0.0008**, hoặc tự nhập mức tip. Khi chưa kết nối, nút dưới cùng là **Connect**; kết nối và tích chọn ví xong, bấm nút trên trang để bán và xác nhận trong ví (bài này không có ảnh kết quả thành công).

Phần giới thiệu đầu trang và dòng 「bên chịu phí」 trong hướng dẫn lại ghi: địa chỉ đầu trả phí dịch vụ, **địa chỉ cuối trả tip Jito**. Điều này không khớp với câu 「tip ưu tiên cũng trừ từ ví đầu tiên」trong biểu mẫu. Hãy đọc cả hai chỗ và theo đúng nội dung hiển thị trên trang trước khi gửi.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-04-tip-fees.png" alt="Giải thích phí và tip tăng tốc"><figcaption><p>Đối chiếu phí dịch vụ, tip ưu tiên và phí mạng, rồi chọn mức tip tăng tốc</p></figcaption></figure>

## Kết quả và lưu ý

* Bán theo bó là để nhiều lệnh bán cùng hưởng một mức giá trước khi bán; đây vẫn là giao dịch thật trên chuỗi, nên thử với số lượng nhỏ trước.
* Hãy đảm bảo ví đầu tiên có đủ SOL trả phí dịch vụ (và cả tip ưu tiên theo phần phí trong biểu mẫu, nếu phí được trừ theo giải thích đó).
* Mỗi ví vẫn phải tự chừa SOL cho phí mạng.
* Trang này không có ô chọn DEX; nếu token đã rời đường cong liên kết của pump.fun, hãy xác nhận trước xem công cụ còn dùng được không.

## Câu hỏi thường gặp

### Q: Vì sao phải bán theo bó thay vì bán từng ví?

**A:** Trên đường cong liên kết, mỗi lệnh bán đều đẩy giá xuống, bán lần lượt sẽ càng về sau càng lỗ; bán theo bó giúp các lệnh bán được thực thi tập trung nhất có thể.

### Q: Phí dịch vụ và tip do ai trả?

**A:** Ô phí trong biểu mẫu ghi: phí dịch vụ và tip ưu tiên đều trừ từ ví đầu tiên; phí mạng do ví phát giao dịch đó tự trả. Phần giới thiệu đầu trang và hướng dẫn lại ghi 「địa chỉ cuối trả tip Jito」. Khi hai chỗ lệch nhau, hãy theo hiển thị trên trang trước khi gửi và đảm bảo các ví liên quan đều đủ SOL.

### Q: Hỗ trợ tối đa bao nhiêu địa chỉ?

**A:** Hướng dẫn trên trang ghi tối đa 34 địa chỉ mỗi lần chạy theo bó.

### Q: Có phải ví nào cũng cần SOL không?

**A:** Có. Mỗi địa chỉ dùng số dư của chính nó để trả phí mạng, kể cả khi phí dịch vụ do địa chỉ đầu chịu.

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
