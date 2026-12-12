---
description: Dùng ví nhập liên tục đặt lệnh mua nhỏ cho token pump.fun, tự kiểm soát khoảng tiền, thứ tự và khoảng cách giữa các lệnh.
---

# Tạo giao dịch nhỏ Pump

“Giao dịch nhỏ”dùng các ví nhập để lặp lại nhiều lệnh mua nhỏ cho token đã chọn. Bạn đặt được khoảng tiền mỗi lần mua, khoảng cách thực thi, thứ tự ví và có giới hạn số vòng hay không. Việc token có lên trang chủ Pump hay không do quy tắc của nền tảng quyết định, công cụ không bảo đảm kết quả hiển thị. Trong lúc chạy, hãy để trang luôn mở.

## Video hướng dẫn

{% embed url="https://youtu.be/0AH0olcxezI" %}

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)), mạng là **Solana Mainnet**.
2. Địa chỉ token còn giao dịch được trên sàn đã chọn (nền tảng mặc định trên trang là **Pump**; trong ô chọn còn có Raydium, PumpSwap, BonkFun...).
3. Các ví nhập dùng để giao dịch nhỏ, mỗi ví tự chuẩn bị tiền mua, phí mạng và trả phí dịch vụ theo từng lệnh.
4. **Phí (lấy theo hiển thị hiện tại trên trang)**: **0.001 SOL / lệnh**, trừ cùng lệnh mua đó và do ví thực thi trả.

## Các bước thao tác

### 1. Mở trang giao dịch nhỏ

Mở: [https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)

Tiêu đề trang là “Giao dịch nhỏ”. Nhấp **Connect** để kết nối ví.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-01-full.png" alt="Toàn trang giao dịch nhỏ khi chưa kết nối"><figcaption><p>Toàn trang khi chưa kết nối: token giao dịch, danh sách ví, thiết lập giao dịch và log thực thi đang trống</p></figcaption></figure>

### 2. Chọn token và sàn giao dịch

Trong “01 Token giao dịch”, điền token theo gợi ý “Chọn hoặc nhập địa chỉ token” và xác nhận sàn giao dịch (trong ảnh là **Pump**). Danh sách chọn gồm Raydium, Pump, PumpSwap, BonkFun, BoopFun, Moonit, Meteora, Orca... Nếu token đã rời đường cong liên kết, trang có thể không chạy tiếp được; khi đó phải chọn đúng sàn token đang nằm.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-02-token.png" alt="Ô token giao dịch đang trống và ô chọn sàn"><figcaption><p>Điền địa chỉ token giao dịch và xác nhận sàn (ví dụ Pump)</p></figcaption></figure>

### 3. Nhập ví giao dịch

Trong “02 Danh sách ví”, nhấp “Nhập ví”. Trạng thái trống gợi ý: chưa nhập ví nào, nhấp “Nhập ví” để thêm. Các cột của bảng gồm: #, địa chỉ, số dư SOL, số lần giao dịch, thao tác. Khu tổng hợp hiển thị số địa chỉ, số dư SOL và số dư GTOKENTOOL.

{% hint style="warning" %}
Đừng dán private key vào chat. Nhập xong có thể làm mới để đối chiếu số dư; ví nào có số dư thấp hơn tiền một lệnh cộng khoản dự phòng thì có thể bị bỏ qua.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-03-wallets-empty.png" alt="Danh sách ví giao dịch nhỏ đang trống"><figcaption><p>Nhập các ví dùng để giao dịch nhỏ; chưa nhập thì danh sách trống</p></figcaption></figure>

### 4. Đặt tham số giao dịch

Trong “03 Thiết lập giao dịch”, cấu hình (khi nhiệm vụ chưa bắt đầu):

* **Số tiền mua mỗi lần**: đặt được khoảng (ví dụ mặc định trên trang khoảng 0.01–0.02); hai đầu bằng nhau là số tiền cố định. Có công tắc “Ngẫu nhiên”.
* **Khoảng cách thực thi (giây)**
* **Thứ tự thực thi của ví**: “Theo thứ tự”hoặc “Ngẫu nhiên”
* **Thêm phí thợ đào (Gas)**: “Mặc định”hoặc “Nhanh”...
* **Số vòng giao dịch**: tắt thì chạy liên tục đến khi bạn dừng tay; bật thì đặt số vòng và tự dừng

Khi chưa kết nối, nút là **Connect**; kết nối và tích chọn ví xong, bấm nút trên trang để bắt đầu. Phí hiển thị là **0.001 SOL / lệnh**. Cần đổi tham số thì dừng trước rồi bắt đầu lại.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-04-settings.png" alt="Thiết lập giao dịch và phí"><figcaption><p>Đặt số tiền mua mỗi lần, khoảng cách thực thi, thứ tự ví, Gas và số vòng; phí 0.001 SOL / lệnh</p></figcaption></figure>

### 5. Xem log thực thi

“Log thực thi”bằng 0 khi chưa chạy. Bảng trống có ghi chú: mỗi lần thực thi sẽ hiện ở đây kèm ví, thời gian và mã giao dịch. Bài này chỉ đăng log trống, không chụp mã giao dịch thật.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-05-log-empty.png" alt="Log thực thi đang trống"><figcaption><p>Log thực thi trống khi chưa bắt đầu; bắt đầu xong sẽ hiện thời gian, ví và mã giao dịch theo từng lệnh</p></figcaption></figure>

## Kết quả và lưu ý

* Mỗi lệnh đều là giao dịch thật trên chuỗi; đóng hoặc tải lại trang sẽ làm đứt vòng lặp.
* Trang gợi ý rằng lệnh từ khoảng 0.01 SOL trở lên mới dễ được trang chủ Pump hiển thị, và cũng không bảo đảm lên trang chủ.
* Một lệnh thất bại thường chỉ ảnh hưởng lệnh đó, vòng lặp tiếp tục sau khoảng nghỉ; ví không đủ số dư có thể bị bỏ qua.
* Các ví này do chính bạn nạp tiền, nhưng trên chuỗi vẫn có thể bị phân tích và gom thành một nhóm.

## Câu hỏi thường gặp

### Q: Giao dịch nhỏ có bảo đảm token lên trang chủ Pump không?

**A:** Không. Thứ tự trên trang chủ do Pump quyết định. Việc lặp lại các lệnh mua nhỏ chỉ làm tăng mức độ sôi động của giao dịch công khai, không phải bảo đảm kết quả.

### Q: Chi phí thật của một lệnh là bao nhiêu?

**A:** Mỗi lệnh 0.001 SOL phí dịch vụ, cộng phí mạng và phí ưu tiên; SOL dùng để mua sẽ thành token trong ví, phần thực sự mất đi là phí và trượt giá.

### Q: Ví không đủ số dư thì sao?

**A:** Hướng dẫn trên trang ghi: thấp hơn tiền một lệnh cộng khoản dự phòng thì bỏ qua ví đó và chuyển sang ví kế tiếp, cả vòng không vì thế mà dừng.

### Q: Private key có bị tải lên không?

**A:** Theo giải thích trên trang, ví nhập được giải mã và ký ngay trên trình duyệt, chỉ giao dịch đã ký mới lên chuỗi; hãy tự sao lưu và đừng gửi private key cho người khác.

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
