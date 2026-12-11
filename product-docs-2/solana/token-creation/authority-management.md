---
description: Từ bỏ quyền mint thêm, đóng băng và cập nhật metadata của token Solana. Đã từ bỏ là không thể khôi phục.
---

# Quản lý quyền Solana (mint thêm, đóng băng, từ bỏ quyền)

Bài này hướng dẫn cách dùng GTokenTool để từ bỏ ba quyền của token Solana: mint thêm, đóng băng và cập nhật metadata. Từ bỏ xong, các thiết lập này cố định và dự án cũng không đổi được nữa — đây là bước nhiều dự án làm trước khi mở giao dịch hoặc trước khi xây dựng niềm tin với cộng đồng.

* **Từ bỏ quyền mint thêm**: khóa tổng cung, sau đó không mint thêm token được nữa.
* **Từ bỏ quyền đóng băng**: sau đó không đóng băng token của bất kỳ người nắm giữ nào được nữa.
* **Từ bỏ quyền cập nhật**: khóa thông tin token (tên, biểu tượng...), sau đó không sửa được nữa.

{% hint style="success" %}
Token phát hành trên GTokenTool và đã tải Logo lên sẽ có đủ ba quyền này; token phát hành trên nền tảng khác có thể chỉ có hai hoặc một quyền. Dù token được tạo ở đâu, đều có thể dùng GTokenTool để từ bỏ quyền.
{% endhint %}

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## Chuẩn bị

1. Ví Solana đang giữ quyền tương ứng của token. Chỉ ví đang giữ quyền mới ký từ bỏ được.
2. Trong ví có đủ SOL để trả phí (trang hiển thị phí dịch vụ 0.05 SOL).
3. Địa chỉ token cần thao tác.

## Các bước thao tác

### 1. Vào trang "Từ bỏ quyền" và kết nối ví

Mở trang quản lý quyền: [https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)

Kết nối ví và chọn nút mạng **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltok-auth-connect-modal.png" alt=""><figcaption><p>Kết nối ví và chọn mainnet</p></figcaption></figure>

### 2. Nhập địa chỉ token và tải dữ liệu

Điền địa chỉ token vào ô "Địa chỉ token" rồi tải lên. Trang sẽ hiển thị thông tin token (tên, chuẩn token, tổng cung), còn khu "Kiểm soát quyền" bên dưới liệt kê ba mục: từ bỏ quyền đóng băng, từ bỏ quyền mint thêm, từ bỏ quyền cập nhật.

<figure><img src="../../.gitbook/assets/en-soltok-auth-loaded.png" alt=""><figcaption><p>Nhập thông tin token và tải lên</p></figcaption></figure>

### 3. Xác định ví có quyền tương ứng hay không

Nếu một quyền hiển thị dưới dạng công tắc bấm được, nghĩa là ví đang kết nối giữ quyền đó và có thể từ bỏ.

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>Trang hiển thị khi quyền chưa từ bỏ</p></figcaption></figure>

Nếu một quyền hiển thị "Đã từ bỏ", nghĩa là ví đang kết nối không có quyền đó và không thao tác được. Bạn chỉ thao tác được trên quyền mình đang giữ.

<figure><img src="../../.gitbook/assets/en-soltok-auth-revoked.png" alt=""><figcaption><p>Trang hiển thị khi đã từ bỏ</p></figcaption></figure>

### 4. Chọn quyền muốn từ bỏ và xác nhận

Bật công tắc của quyền muốn từ bỏ, rồi nhấp nút xác nhận (giao diện hiện tại là "Xác nhận và ký"), ví sẽ bật cửa sổ xác nhận giao dịch. Xác nhận trong ví xong, trang sẽ báo thao tác thành công.

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>Xác nhận trong ví</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>Thông báo thao tác thành công</p></figcaption></figure>

{% hint style="warning" %}
Phải bật ít nhất một công tắc quyền thì nút xác nhận mới bấm được.
{% endhint %}

## Kết quả và lưu ý

* Trang báo thao tác thành công, tải lại token là quyền tương ứng sẽ hiển thị "Đã từ bỏ".
* Từ bỏ quyền có hiệu lực vĩnh viễn, không thể hủy. Hãy kiểm tra kỹ trước khi thao tác.
* Từ bỏ quyền không ảnh hưởng đến việc giao dịch và chuyển token bình thường.

## Câu hỏi thường gặp

### Q: Từ bỏ quyền token rồi có khôi phục được không?

**A:** Không. Đã từ bỏ là thao tác có hiệu lực vĩnh viễn, không thể hủy.

### Q: Vì sao phải từ bỏ quyền?

**A:** Từ bỏ quyền giúp dự án minh bạch hơn và tăng niềm tin của cộng đồng.

### Q: Nên từ bỏ quyền nào trước?

**A:** Thường là quyền Mint (mint thêm) và Freeze (đóng băng), để đảm bảo nguồn cung token và tài khoản của người nắm giữ được an toàn.

### Q: Từ bỏ quyền có ảnh hưởng đến giao dịch token không?

**A:** Không, giao dịch và chuyển token bình thường không bị ảnh hưởng.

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
