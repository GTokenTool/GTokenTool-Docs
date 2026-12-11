# Hướng dẫn thuê năng lượng Tron

Công cụ thuê năng lượng của GTokenTool dùng để mua năng lượng TRON theo giờ: chọn lượng thuê và thời hạn, thanh toán bằng ví, năng lượng sẽ được ủy quyền cho địa chỉ thanh toán, nhận sau khoảng **6 giây**. Một giao dịch TRC-20 thường tốn khoảng 32,000 năng lượng, thuê năng lượng thường rẻ hơn đốt TRX trực tiếp.

Mỗi lần thuê từ **65,000**, tối đa **2,000,000,000** năng lượng; thời hạn hỗ trợ 15 phút, 1 giờ, 3 giờ và 1 ngày. Giá tính theo giá thị trường và có mức trần **100 sun / năng lượng**, khi thị trường vượt trần thì đơn sẽ dừng lại.

## Chuẩn bị

1. TronLink, hoặc bất kỳ ví trình duyệt nào inject đối tượng TRON.
2. Trong ví có đủ TRX trả tiền thuê và phí mạng; đối tượng được ủy quyền năng lượng chính là địa chỉ thanh toán.
3. Xác định lượng năng lượng cần: một giao dịch TRC-20 thông thường khoảng 32,000 năng lượng, mỗi lần thuê tối thiểu 65,000.
4. Chọn mạng 「Mạng chính thức」.

## Các bước thao tác

### 1. Mở trang thuê năng lượng

Mở trang: [https://tron.gtokentool.com/energy](https://tron.gtokentool.com/energy)

Trang hiển thị giá năng lượng thị trường hiện tại, khối lượng đặt tối thiểu/tối đa và các thời hạn được hỗ trợ.

<figure><img src="../.gitbook/assets/en-tron2-energy-form.png" alt="Đơn thuê năng lượng"><figcaption><p>Điền lượng thuê và thời hạn</p></figcaption></figure>

### 2. Kết nối ví

Nhấp 「Kết nối ví」ở góc phải trên và cấp quyền cho TronLink. Năng lượng được ủy quyền cho địa chỉ ví bạn thanh toán; ô 「Nơi nhận thanh toán」trên trang là địa chỉ thu tiền của thị trường, không cần điền.

### 3. Điền lượng thuê

Trong 「Lượng thuê」điền số năng lượng cần, mỗi lần trong khoảng 65,000–2,000,000,000. Cũng có thể dùng nút nhanh để cộng thêm 65,000, 100,000 hoặc 1,000,000 năng lượng.

### 4. Chọn thời hạn thuê

Thời hạn hỗ trợ 15 phút, 1 giờ, 3 giờ và 1 ngày. Thuê lâu hơn giá chỉ cao hơn chút, hãy chọn theo thời gian dùng thực tế.

### 5. Kiểm tra báo giá

Điền xong, bên phải hiển thị thông tin đơn, số tiền phải trả và số lần 「dự kiến chuyển được」. Báo giá tính theo giá cố định, giá khớp thực tế lấy theo giá thị trường lúc đặt và được bảo vệ bởi mức trần 100 sun / năng lượng.

Ví dụ: thuê 100,000 năng lượng trong 1 giờ, báo giá khoảng **8.75 TRX**, dự kiến hoàn thành 3 giao dịch TRC-20 thông thường.

<figure><img src="../.gitbook/assets/en-tron2-energy-quote.png" alt="Báo giá năng lượng"><figcaption><p>Thông tin đơn, số tiền phải trả và số lần chuyển dự kiến</p></figcaption></figure>

### 6. Thanh toán và xác nhận nhận năng lượng

Nhấp 「Thanh toán ngay」và xác nhận giao dịch trong ví. Thanh toán thành công, năng lượng thường về sau khoảng 6 giây, trang chờ tối đa 90 giây; nhận được là gửi giao dịch tiếp được.

{% hint style="info" %}
Năng lượng là quyền sử dụng mua theo thời hạn cố định, hết hạn tự mất hiệu lực, không cần stake TRX và không có thời gian chờ mở khóa.
{% endhint %}

## Kết quả và lưu ý

* Năng lượng mua theo giá thị trường, mỗi lần tối thiểu 65,000, giá trần 100 sun / năng lượng.
* Đơn chỉ được tạo khi khớp được theo báo giá, không chấp nhận khớp một phần; thuê thất bại không bị trừ tiền.
* Năng lượng được ủy quyền cho địa chỉ ví thanh toán, thường nhận sau khoảng 6 giây.
* Chuyển TRC-20 tốn năng lượng, băng thông chỉ lo phần kích thước giao dịch; trong ví vẫn nên để lại một ít TRX.
* Năng lượng hết hạn là mất hiệu lực; cần dùng tiếp thì đặt đơn mới.

## Câu hỏi thường gặp

### Q: Thuê thất bại có bị trừ tiền không?

**A:** Không. Đơn chỉ được tạo khi khớp được, không chấp nhận khớp một phần; lần thuê không thành công không phát sinh phí.

### Q: Thuê năng lượng có phải stake TRX không?

**A:** Không. Bạn mua năng lượng theo thời hạn cố định, hết hạn là mất hiệu lực, không stake, không có thời gian chờ mở khóa.

### Q: Vì sao tối thiểu phải thuê 65,000?

**A:** Thị trường từ chối đơn 64,000 trở xuống, nên công cụ đặt mức khởi điểm 65,000 để tránh đặt một đơn chắc chắn thất bại.

### Q: Bao lâu thì nhận được?

**A:** Thường khoảng 6 giây. Trang chờ tối đa 90 giây, nhận được sẽ báo ngay là dùng tiếp được.

### Q: Cần năng lượng hay băng thông?

**A:** Chuyển TRC-20 tốn năng lượng, băng thông chỉ lo phần kích thước giao dịch. Thiếu cả hai thì giao dịch thất bại, nên trong ví vẫn nên để lại một ít TRX.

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
