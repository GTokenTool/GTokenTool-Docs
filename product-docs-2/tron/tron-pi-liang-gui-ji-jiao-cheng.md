# Hướng dẫn thu gom hàng loạt trên Tron

Công cụ thu gom hàng loạt của GTokenTool dùng để gom TRX hoặc tài sản TRC-20 trong nhiều ví về một địa chỉ: dán private key của các ví nguồn, đặt địa chỉ nhận và số lượng, công cụ sẽ ký và gửi từng khoản.

Phí dịch vụ nền tảng là **2 TRX / mỗi địa chỉ được thu gom**, năng lượng mạng tính riêng; ví nguồn không có năng lượng thì công cụ thuê trước **65,000** năng lượng rồi mới gửi. Private key chỉ dùng trong bộ nhớ của trang này để ký tại máy.

## Video hướng dẫn

{% embed url="https://youtu.be/yYtEoT5L_wA" %}

## Chuẩn bị

1. Một địa chỉ đích để nhận tài sản.
2. Danh sách private key của các ví nguồn, mỗi dòng một key; nên chỉ dùng ví tạm chuyên để thu gom, đừng dán private key ví chính.
3. Mỗi ví nguồn tự trả phí mạng; địa chỉ không đủ số dư trả phí dịch vụ sẽ bị liệt kê là bất thường.
4. Thu gom TRC-20 thì chuẩn bị địa chỉ hợp đồng token; thu gom TRX thì để trống.

## Các bước thao tác

### 1. Mở trang thu gom

Mở trang: [https://tron.gtokentool.com/collect](https://tron.gtokentool.com/collect)

Thu gom hàng loạt không cần kết nối ví chính: tài sản đến từ các private key bạn dán bên dưới, địa chỉ đích điền riêng.

### 2. Đặt mục tiêu thu gom

* **Địa chỉ hợp đồng token**: để trống là thu gom TRX; điền địa chỉ hợp đồng TRC-20 là thu gom token đó. Khi thu gom TRC-20, TRX trong ví không bị chuyển theo.
* **Thu gom về**: điền địa chỉ nhận tài sản, mọi ví nguồn đều chuyển về địa chỉ này.
* **Mỗi ví chuyển bao nhiêu**: để trống nghĩa là thu gom **toàn bộ số dư** hiện có; cũng có thể điền số lượng cố định.

Khi thu gom TRX, phí dịch vụ và phí băng thông được trừ từ ví nguồn.

<figure><img src="../.gitbook/assets/en-tron2-collect-target.png" alt="Đặt mục tiêu thu gom"><figcaption><p>Điền địa chỉ thu gom và số lượng mỗi ví chuyển</p></figcaption></figure>

### 3. Nhập ví nguồn

Dán private key của ví vào ô private key, mỗi dòng một key, cũng hỗ trợ cách nhau bằng dấu phẩy hoặc dấu cách.

Private key chỉ dùng trong bộ nhớ của trang này để ký tại máy: không tải lên, không ghi vào bộ nhớ trình duyệt, không gửi tới bất kỳ máy chủ nào. Chỉ điền ví tạm chuyên để thu gom, đừng dán private key ví chính.

<figure><img src="../.gitbook/assets/en-tron2-collect-import.png" alt="Nhập ví nguồn"><figcaption><p>Mỗi dòng một private key, private key chỉ ký tại máy</p></figcaption></figure>

### 4. Kiểm tra phí và địa chỉ bất thường

* **Phí dịch vụ**: mỗi địa chỉ được thu gom thu 2 TRX, trang sẽ tổng hợp trước.
* **Năng lượng mạng**: tính riêng. Ví nguồn không có năng lượng thì công cụ thuê trước 65,000 năng lượng rồi mới gửi; khi thu gom TRX, khoản này trừ từ ví nguồn.

Địa chỉ không đủ số dư trả phí dịch vụ sẽ được liệt kê là bất thường trước, không ký ngay.

<figure><img src="../.gitbook/assets/en-tron2-collect-fee.png" alt="Kiểm tra phí"><figcaption><p>Kiểm tra phí 2 TRX / địa chỉ rồi nhấp 「Bắt đầu thu gom」</p></figcaption></figure>

### 5. Bắt đầu thu gom

Nhấp 「Bắt đầu thu gom」và xác nhận theo hướng dẫn. Giao dịch được gửi theo lô 5 giao dịch, khi tra số dư thì xử lý song song 4 địa chỉ một lượt.

「Mỗi ví chuyển bao nhiêu」để trống là toàn bộ số dư; điền số cố định thì mỗi ví nguồn chỉ chuyển đúng số đó, phần còn lại giữ trong ví cũ.

{% hint style="warning" %}
Không điền số lượng thì công cụ sẽ chuyển toàn bộ tài sản trong ví. Lần đầu dùng, nên chạy thử với một ví nhỏ, chắc chắn địa chỉ đích và số lượng đặt đúng rồi mới làm với danh sách lớn.
{% endhint %}

## Kết quả và lưu ý

* Phí dịch vụ là 2 TRX cho mỗi địa chỉ được thu gom, năng lượng mạng tính riêng.
* Thu gom TRC-20 không chuyển theo TRX trong ví; thu gom TRX sẽ trừ phí dịch vụ và phí băng thông.
* 「Mỗi ví chuyển bao nhiêu」để trống nghĩa là toàn bộ số dư; điền số cố định thì phần còn lại giữ trong ví cũ.
* Ví nguồn không có năng lượng sẽ được thuê trước 65,000 năng lượng; khi thu gom TRX, khoản này trừ từ ví nguồn.
* Private key chỉ dùng trong bộ nhớ trang này để ký, không tải lên máy chủ và không ghi vào bộ nhớ trình duyệt.

## Câu hỏi thường gặp

### Q: Private key có bị tải lên không?

**A:** Không. Private key chỉ tồn tại trong bộ nhớ trang, giao dịch được tạo và ký trong trình duyệt, chỉ giao dịch đã ký mới được phát đi.

### Q: Vì sao nên thử với một địa chỉ nhỏ trước?

**A:** Thu gom là chuyển tài sản thật theo private key bạn dán. Chạy thử một địa chỉ nhỏ giúp chắc chắn địa chỉ đích và số lượng đặt đúng rồi mới chạy cả danh sách.

### Q: 2 TRX là trả cho cái gì?

**A:** Đó là phí dịch vụ thu gom một địa chỉ. Năng lượng mạng cần cho giao dịch là khoản khác, ví nguồn không có năng lượng sẽ được thuê tạm.

### Q: Có giữ lại một ít số dư được không?

**A:** Được, điền số cố định vào 「Mỗi ví chuyển bao nhiêu」, phần còn lại sẽ ở lại ví cũ.

### Q: Thu gom TRC-20 có chuyển theo TRX không?

**A:** Không. Thu gom TRC-20 chỉ chuyển token đó; chỉ khi thu gom TRX mới đụng đến TRX trong ví.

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
