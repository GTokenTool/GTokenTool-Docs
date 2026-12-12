---
description: Dùng ví giữ quyền rút để thu phần phí chuyển của Token-2022 đang bị giữ lại trong các tài khoản về tài khoản của bạn.
---

# Rút thuế SPL Token 2022

Với token Token-2022 có phần mở rộng thuế chuyển, phí thu được mỗi lần chuyển không về thẳng tài khoản mà bị giữ lại trong từng tài khoản nắm giữ. Công cụ rút thuế sẽ quét các khoản đang bị giữ này và rút về tài khoản token đứng tên ví giữ quyền rút.

Công cụ chỉ dùng cho token Token-2022 có phần mở rộng thuế chuyển. Token SPL chuẩn, token đời cũ và Token-2022 không có phần mở rộng phí sẽ được báo không hỗ trợ ngay khi nhập địa chỉ: các token này không giữ lại phí nên không có gì để rút. Cách tạo token có phí xem [Tạo token phí giao dịch SPL Token 2022](token-2022-creation.md).

## Chuẩn bị

Trước khi bắt đầu, hãy xác nhận hai điều:

* **Ví kết nối phải đang là quyền rút của token đó** (withdraw withheld authority). Nếu quyền rút đã bị từ bỏ hoặc chưa từng được thiết lập thì phần phí bị giữ không giải phóng được, sẽ nằm mãi trong tài khoản nắm giữ; bản thân cấu hình thuế chuyển cũng chỉ ví đang có quyền mới sửa được.
* **Ví có ít nhất 0.052 SOL.** Công cụ phải trả phí mạng và phí ưu tiên trước khi bắt đầu quét, còn phí dịch vụ 0.05 SOL được cộng vào giao dịch rút cuối cùng.

## Các bước thao tác

### 1. Chọn token

Mở “Rút thuế”, chọn token Token-2022 từ danh sách token trong ví hoặc dán trực tiếp địa chỉ token. Trang sẽ đọc mint trên chuỗi và kiểm tra xem token có cấu hình thuế chuyển hay không.

<figure><img src="../../.gitbook/assets/en-soltokb-fee-address.png" alt=""><figcaption><p>Nhập token Token-2022</p></figcaption></figure>

### 2. Kết nối ví đang giữ quyền rút

Kết nối ví đang giữ quyền rút. Địa chỉ quyền rút hiển thị trên trang phải trùng với địa chỉ ví đang kết nối.

<figure><img src="../../.gitbook/assets/image (290).png" alt=""><figcaption><p>Địa chỉ quyền rút trùng với địa chỉ ví đang kết nối</p></figcaption></figure>

### 3. Quét và rút

Nhấp quét rồi xác nhận rút. Công cụ sẽ quét khoản phí bị giữ trong toàn bộ token account của token đó (gồm cả ví kho bạc của pool và tài khoản chương trình), chỉ gom những tài khoản có số dư bị giữ lớn hơn 0 vào giao dịch và hiển thị số tài khoản khớp trên trang.

<figure><img src="../../.gitbook/assets/image (294).png" alt=""><figcaption><p>Nhấp quét và rút</p></figcaption></figure>

* Mỗi giao dịch chứa tối đa 30 tài khoản; mọi giao dịch dùng chung một blockhash, ký một lần rồi gửi lần lượt và xác nhận từng giao dịch.
* Phí bị giữ sẽ vào tài khoản token liên kết của bạn cho token đó. Nếu tài khoản chưa tồn tại, giao dịch đầu tiên sẽ tự tạo, tiền thuê khoảng 0.00204 SOL, sau này đóng tài khoản có thể lấy lại.
* Cuối cùng trang sẽ đưa link của giao dịch rút cuối.

## Đọc kết quả thế nào

* Rút phí không mint thêm token và không đổi tổng cung: phí đã bị trừ từ bên trả ở mỗi lần chuyển, rút chỉ là chuyển khoản bị giữ vào tài khoản của bạn.
* Số lượng thực tế có thể khác kết quả tính "khối lượng giao dịch × thuế suất": thuế suất do mức phí cơ sở và mức trần mỗi lần chuyển cùng quyết định, còn số dư bị giữ là tổng cộng dồn của nhiều lần chuyển, có thể trải qua cả giai đoạn trước và sau khi đổi mức phí.
* Nếu báo "Không có phí để rút", thường là sau khi bật thuế chuyển chưa có lần chuyển nào, hoặc đã rút rồi. Chuyển vào pool hay tài khoản chương trình cũng bị tính thuế và cũng được cộng vào phần bị giữ.
* Không rút được phí sang ví khác: giao dịch rút do ví giữ quyền ký nên chỉ chuyển vào tài khoản token của chính ví đó. Muốn rút sang địa chỉ khác thì phải chuyển quyền rút cho địa chỉ đó trước.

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
