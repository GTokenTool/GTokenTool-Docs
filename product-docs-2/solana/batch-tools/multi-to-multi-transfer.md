---
description: "Chuyển Solana nhiều-nhiều: nhiều ví gửi khớp theo dòng, mỗi dòng chuyển tới một địa chỉ nhận."
---

# Hướng dẫn chuyển nhiều-nhiều Solana

Công cụ chuyển nhiều-nhiều của GTokenTool dùng cho việc chuyển tiền có đích danh **nhiều ví gửi → nhiều địa chỉ nhận**: khóa riêng ở dòng N ứng với địa chỉ nhận ở dòng N. Mỗi cặp do chính ví gửi của cặp đó ký và trả phí, phù hợp để điều tiền giữa nhiều tài khoản. Cũng có thể kết hợp với [gửi hàng loạt](transfer-token.md) (một gửi nhiều) rồi [thu gom hàng loạt](batch-collection.md) khi cần.

Phí dịch vụ nền tảng là **0.001 SOL / cặp**, do **ví gửi của cặp đó** trả (cộng thêm phí mạng).

## Video hướng dẫn

{% embed url="https://youtu.be/vBxTNOHb1wE" %}

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), dùng để kết nối trang (nếu trang yêu cầu).
2. **Khóa riêng của từng địa chỉ gửi** và **địa chỉ nhận** tương ứng (thứ tự dòng phải khớp: khóa riêng dòng N → địa chỉ nhận dòng N).
3. Mỗi ví gửi để đủ SOL trả phí dịch vụ **0.001 SOL**, phí mạng, và đủ tài sản cần chuyển.
4. Chọn mạng **Mainnet (Main)**. Ảnh demo có thể hiện 「Connect」khi chưa kết nối; khi thao tác thật hãy chọn mainnet.
5. Khóa riêng nhập vào chỉ được ký trên trình duyệt, không tải lên; dù vậy vẫn nên dùng ví phụ số dư nhỏ và kiểm tra đúng tên miền chính thức.

## Các bước thao tác

Trang chia ba bước: **Chuẩn bị → Xác định → Gửi**. Bước 1 dưới đây có ảnh chụp giao diện mới; bước 2 và 3 chưa có ảnh mới nên phần mô tả dựa trên chữ hiện có trên trang — khi thao tác, hãy theo biểu mẫu thực tế.

### 1. Mở trang và hoàn tất bước 「Chuẩn bị」

Mở trang: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer)

Chọn **Solana Mainnet** ở góc phải trên. Trong 「Chuẩn bị」điền:

* **Địa chỉ token**: Mint của token cần chuyển; **để trống thì chuyển SOL**
* **Địa chỉ gửi (khóa riêng)**: mỗi dòng một khóa riêng; có thể tải tệp lên hoặc xóa trắng để nhập lại
* **Địa chỉ nhận**: mỗi dòng một địa chỉ công khai, khớp từng dòng với khóa riêng bên trái

Kiểm tra số dòng hai bên bằng nhau và địa chỉ không sai, rồi bấm 「Tiếp theo」. Cuối trang hiển thị mức phí khoảng **0.001 SOL** (tính theo cặp).

<figure><img src="../../.gitbook/assets/en-solliq-m2m-prepare.png" alt="Bước chuẩn bị chuyển nhiều-nhiều"><figcaption><p>Chuyển nhiều-nhiều · Bước 1 chuẩn bị</p></figcaption></figure>

### 2. 「Xác định」: đặt số lượng và khoảng cách

Vào 「Xác định」, trang tổng hợp thông tin token, số cặp địa chỉ và phí dự kiến. Tại đây thiết lập:

**Số lượng chuyển (chọn một):**

* **Số tiền cố định**: mỗi cặp chuyển cùng một lượng
* **Toàn bộ số dư**: chuyển hết số dư khả dụng của token đó (hoặc SOL)
* **Giữ lại số lượng cố định**: giữ lại một lượng, phần còn lại chuyển đi
* **Khoảng ngẫu nhiên**: ngẫu nhiên trong khoảng min / max
* **Số tiền tùy chỉnh**: đặt riêng cho từng cặp

**Khoảng cách thời gian (tùy chọn):**

* **Không giãn cách**: gửi song song tối đa
* **Giãn cách cố định / ngẫu nhiên**: gửi **tuần tự** theo khoảng cách, giảm dồn dập request trong thời gian ngắn

Làm mới số dư, chắc chắn các ví gửi đủ tài sản rồi bấm nút gửi để sang bước tiếp theo.

{% hint style="warning" %}
Giao dịch trên chuỗi không thể đảo ngược. Địa chỉ nhận sai sẽ mất tài sản vĩnh viễn, hãy soát từng dòng trước khi gửi.
{% endhint %}

### 3. 「Gửi」và xem kết quả

Thực hiện giao dịch ở bước 「Gửi」. Càng nhiều cặp địa chỉ càng lâu, đừng tải lại trang trong lúc chạy. Xong có thể xem trạng thái và mã giao dịch từng lệnh, dán sang [Solscan](https://solscan.io) để đối chiếu.

{% hint style="info" %}
Khóa riêng chỉ dùng cục bộ để ký, nền tảng không thu thập hay tải lên. GTokenTool không bao giờ hỏi khóa riêng của bạn. Nên dùng ví phụ số dư nhỏ; khi sao chép khóa riêng nhớ để ý môi trường xung quanh.
{% endhint %}

## Kết quả và lưu ý

* Trạng thái thành công và mã giao dịch tra được trên trình duyệt khối tức là cặp đó đã lên chuỗi.
* Phí **0.001 SOL / cặp** do ví gửi tương ứng trả; chỉ cần một ví gửi thiếu SOL là cặp đó có thể thất bại.
* Không giãn cách là gửi song song; đặt giãn cách là gửi tuần tự. Chữ trên các nút lấy theo trang thực tế (bước 2 và 3 lần này chưa có ảnh mới).

## Câu hỏi thường gặp

### Q: Khóa riêng gửi và địa chỉ nhận khớp nhau thế nào?

**A:** Khớp theo dòng: khóa riêng dòng N chuyển tới địa chỉ nhận dòng N. Số dòng hai bên phải bằng nhau.

### Q: Mỗi cặp có thể chuyển số lượng khác nhau không?

**A:** Được. Chọn 「Số tiền tùy chỉnh」, hoặc dùng 「Khoảng ngẫu nhiên」để tạo số lượng khác nhau.

### Q: Khóa riêng có an toàn không?

**A:** Khóa riêng chỉ được ký trên trình duyệt, không lưu lên máy chủ. Dù vậy vẫn nên dùng ví phụ số dư nhỏ và chắc chắn đang truy cập đúng trang chính thức.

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
