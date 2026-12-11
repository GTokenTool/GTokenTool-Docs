---
description: Dùng quyền đóng băng của token để đóng băng hoặc mở đóng băng tài khoản nắm giữ, từng địa chỉ hoặc hàng loạt.
---

# Đóng băng tài khoản Solana

Công cụ đóng băng tài khoản cho phép dự án đang giữ quyền đóng băng (Freeze Authority) khóa tài khoản token của một người dùng chỉ định. Tài khoản bị đóng băng thì không nhận thêm được token đó, cũng không chuyển ra được — tương đương việc "chặn" trên chuỗi. Sau đó có thể mở đóng băng bất cứ lúc nào. Hỗ trợ cả token SPL và Token-2022.

Dùng phổ biến khi: bị hack hoặc mất token thì đóng băng tài sản bị đánh cắp để chặn chuyển tiếp; hạn chế người dùng xấu và bot thao tác trên token của dự án. Công cụ thao tác được từng địa chỉ, hoặc lọc tài khoản nắm giữ rồi chạy hàng loạt.

## Chuẩn bị

1. Lúc tạo token đã giữ lại quyền đóng băng, và ví đang kết nối chính là địa chỉ giữ quyền đóng băng. Nếu quyền đóng băng đã bị từ bỏ thì không dùng được tính năng này.
2. Địa chỉ đích cần đóng băng (hoặc mở đóng băng): có thể là địa chỉ ví nắm giữ, cũng có thể là địa chỉ tài khoản token.
3. Trong ví có đủ SOL để trả phí dịch vụ và phí mạng on-chain. Mục "Tóm tắt thao tác" bên phải trang sẽ hiển thị phí lần này (trong ảnh chụp, đóng băng một địa chỉ là 0.05 SOL, đóng băng hàng loạt là 0.0001 SOL / địa chỉ; lấy theo hiển thị thực tế trên trang).

## Các bước thao tác

### 1. Vào trang "Đóng băng tài khoản" và kết nối ví

Mở trang đóng băng tài khoản: [https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)

Kết nối ví và chọn nút mạng **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-connect-modal.png" alt=""><figcaption><p>Kết nối ví và chọn mạng</p></figcaption></figure>

### 2. Chọn cách thao tác: đóng băng / mở đóng băng một địa chỉ

Phía trên trang có hai cách: "Đóng băng / Mở đóng băng" để xử lý một địa chỉ; "Đóng băng / Mở đóng băng hàng loạt" để lọc địa chỉ nắm giữ rồi xử lý cùng lúc (xem bước 4).

Thao tác đơn lẻ thì nhấp "Đóng băng / Mở đóng băng". Mục này dùng để đóng băng hoặc mở đóng băng một ví nắm giữ hay một tài khoản token. Tài khoản bị đóng băng không nhận thêm được token đó và cũng không chuyển ra được.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-single.png" alt=""><figcaption><p>Đóng băng một địa chỉ</p></figcaption></figure>

### 3. Điền địa chỉ, thực hiện "Đóng băng" hoặc "Mở đóng băng"

Trước tiên nhập địa chỉ token vào ô "Địa chỉ token". Tải lên xong, mục "Tóm tắt thao tác" bên phải sẽ hiển thị địa chỉ giữ quyền đóng băng và cho biết ví hiện tại có quyền hay không (chỉ khi hiện "Ví hiện tại có quyền" mới tiếp tục được).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-token.png" alt=""><figcaption><p>Nhập địa chỉ token</p></figcaption></figure>

Sau đó điền lần lượt ở mục "Địa chỉ thao tác":

1. **Loại địa chỉ**: chọn "Địa chỉ ví nắm giữ" hoặc "Địa chỉ tài khoản token".
2. **Địa chỉ**: nhập địa chỉ cần thao tác.
3. **Hành động**: chọn "Đóng băng" hoặc "Mở đóng băng".

Điền xong, phần tóm tắt bên phải sẽ hiển thị ký hiệu token, số token đang giữ của địa chỉ đích và trạng thái đóng băng. Kiểm tra khớp rồi nhấp nút bên phải và xác nhận giao dịch trong ví.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-target.png" alt=""><figcaption><p>Chọn loại địa chỉ, nhập địa chỉ và chọn hành động</p></figcaption></figure>

### 4. Đóng băng / mở đóng băng hàng loạt

Cần xử lý nhiều địa chỉ một lúc thì nhấp "Đóng băng / Mở đóng băng hàng loạt". Công cụ sẽ lọc địa chỉ nắm giữ trước, rồi đóng băng hoặc mở đóng băng đồng loạt cho các tài khoản được chọn.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk.png" alt=""><figcaption><p>Đóng băng hàng loạt</p></figcaption></figure>

**① Nhập địa chỉ token**: như thao tác đơn lẻ, điền địa chỉ token trước.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-token.png" alt=""><figcaption><p>Nhập địa chỉ token</p></figcaption></figure>

**② Chọn loại địa chỉ và hành động**: loại địa chỉ chọn "Địa chỉ ví nắm giữ" hoặc "Địa chỉ tài khoản nắm giữ"; hành động chọn "Đóng băng" hoặc "Mở đóng băng".

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-type.png" alt=""><figcaption><p>Chọn loại địa chỉ và hành động</p></figcaption></figure>

**③ Đặt điều kiện lọc (không bắt buộc)**: điền được "Giá trị nắm giữ" (≥ bao nhiêu SOL) và "Số dư token" (≥ bao nhiêu). Giá trị nắm giữ được quy đổi theo giá hiện tại thành số token; điền cả hai thì địa chỉ thỏa một trong hai điều kiện đều được giữ lại.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-filters.png" alt=""><figcaption><p>Giá trị nắm giữ và số dư token, không bắt buộc</p></figcaption></figure>

**④ Điền whitelist (không bắt buộc)**: mỗi dòng một địa chỉ ví. Địa chỉ trong whitelist sẽ không bị đóng băng.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-allowlist.png" alt=""><figcaption><p>Whitelist (danh sách loại trừ)</p></figcaption></figure>

**⑤ Tạo danh sách đóng băng**: nhấp "Tra địa chỉ ví nắm giữ", các địa chỉ thỏa điều kiện sẽ được đưa vào "blacklist" kèm số lượng địa chỉ. Hãy kiểm tra từng dòng trong danh sách, sau đó gửi thao tác hàng loạt và xác nhận giao dịch trong ví.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-query.png" alt=""><figcaption><p>Tra địa chỉ ví nắm giữ để tạo danh sách đóng băng</p></figcaption></figure>

## Kết quả và lưu ý

* Thao tác xong, có thể nhập lại địa chỉ đó trong phần thao tác đơn lẻ để xem "Trạng thái đóng băng" bên phải và xác nhận kết quả.
* Đóng băng chỉ ảnh hưởng đến tài khoản bị đóng băng, không ảnh hưởng đến lưu thông chung của token.
* Trước khi đóng băng hàng loạt, hãy kiểm tra kỹ blacklist và whitelist để tránh đóng băng nhầm người dùng bình thường. Tài khoản bị đóng băng nhầm có thể khôi phục bằng "Mở đóng băng".

## Câu hỏi thường gặp

### Q: Tính năng chặn (đóng băng) là gì?

**A:** Đóng băng tài khoản là tạm thời hạn chế một tài khoản nhận vào và chuyển ra token này. Tài khoản bị đóng băng không nhận thêm, không chuyển ra hay giao dịch được cho đến khi được mở đóng băng.

### Q: Ai có quyền đóng băng tài khoản?

**A:** Chỉ ví đang giữ quyền Freeze (đóng băng) của token đó mới thực hiện được thao tác đóng băng.

### Q: Tài khoản bị đóng băng còn nhận được token không?

**A:** Không. Tài khoản bị đóng băng không nhận thêm được token đó và cũng không chuyển ra được.

### Q: Đóng băng tài khoản xong thì mở lại thế nào?

**A:** Ví đang giữ quyền Freeze có thể mở đóng băng bất cứ lúc nào ngay trên trang này: chỉ cần chọn hành động "Mở đóng băng".

### Q: Đóng băng tài khoản có ảnh hưởng đến lưu thông bình thường của token không?

**A:** Chỉ ảnh hưởng tài khoản bị đóng băng, không ảnh hưởng đến lưu thông chung của token.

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
