---
description: Đốt lượng token chỉ định từ ví đang kết nối để giảm tổng cung. Đốt xong không thể hoàn tác.
---

# Đốt token Solana

Công cụ đốt token của GTokenTool dùng để hủy token trong ví bạn: đốt xong, phần token đó bị xóa vĩnh viễn khỏi ví và tổng cung giảm theo. Không cần viết hợp đồng, chỉ cần chọn token, điền số lượng và xác nhận trong ví.

Dự án thường dùng để thực hiện kế hoạch giảm phát hoặc các đợt đốt, qua đó thể hiện cam kết lâu dài với cộng đồng. Cần lưu ý: bản thân việc đốt không đảm bảo giá tăng.

## Chuẩn bị

1. Ví Solana, ví dụ Phantom ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Trong ví có đủ SOL. Phí đốt là 0.01 SOL; phí mạng on-chain do ví đang kết nối trả riêng.
3. Địa chỉ hợp đồng token cần đốt và số lượng định đốt. Token phải nằm trong ví đang kết nối.

## Các bước thao tác

### 1. Kết nối ví

Mở trang đốt token của [GTokenTool](https://www.gtokentool.com): [https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)

Nhấp kết nối ví ở góc phải trên, chọn ví Phantom và chọn nút mạng **Main** (mainnet). Ảnh dưới minh họa bằng testnet; thao tác thật thì chọn Main.

<figure><img src="../../.gitbook/assets/en-soltokb-burn-connect.png" alt=""><figcaption><p>Kết nối ví và chọn mạng</p></figcaption></figure>

### 2. Nhập token cần đốt

Điền địa chỉ token cần đốt vào ô địa chỉ token. Tải xong, trang sẽ hiển thị thông tin của token, hãy xác nhận đúng là token bạn muốn thao tác.

<figure><img src="../../.gitbook/assets/en-solburn-loaded.png" alt=""><figcaption><p>Nhập token và tải thông tin</p></figcaption></figure>

### 3. Đặt số lượng đốt

Điền trực tiếp số lượng vào ô "Số lượng đốt", hoặc nhấp 25%, 50%, 75%, Tất cả để tự điền theo tỷ lệ. Bên dưới ô nhập sẽ hiển thị số dư có thể đốt của ví hiện tại để bạn đối chiếu.

{% hint style="warning" %}
Thao tác đốt không thể hoàn tác; token bị hủy sẽ vĩnh viễn rời khỏi lưu thông và không khôi phục được.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solburn-amount.png" alt=""><figcaption><p>Nhập hoặc chọn số lượng đốt</p></figcaption></figure>

### 4. Gửi lệnh đốt

Kiểm tra lại số lượng rồi nhấp "`Xác nhận đốt`", sau đó xác nhận giao dịch trong cửa sổ ví bật lên. Giao dịch xong, trang sẽ báo đốt thành công.


<figure><img src="../../.gitbook/assets/en-solburn-confirm.png" alt=""><figcaption><p>Xác nhận trong ví</p></figcaption></figure>
<figure><img src="../../.gitbook/assets/en-solburn-success.png" alt=""><figcaption><p>Thông báo đốt thành công</p></figcaption></figure>

## Kết quả và lưu ý

* Trang báo đốt thành công thì số dư token trong ví và tổng cung token đều giảm tương ứng.
* Trước khi đốt, hãy chắc chắn bạn hiểu rõ mục đích của việc đốt và tác động của nó đến mô hình kinh tế của dự án.
* Đốt là không thể đảo ngược: đã thực hiện thì token bị đốt vĩnh viễn rời khỏi lưu thông. Nhất định phải kiểm tra kỹ số lượng trước khi gửi, điền nhầm có thể gây thiệt hại kinh tế ngoài ý muốn.

## Câu hỏi thường gặp

### Q: Đóng tài khoản nghĩa là gì?

**A:** Mỗi lần nhận một loại token mới, Solana tự mở cho bạn một tài khoản lưu token tương ứng. "Đóng tài khoản" là đốt toàn bộ token trong tài khoản đó rồi đóng tài khoản lại. Đóng tài khoản không ảnh hưởng đến ví của bạn, không phải lo.

### Q: NFT có đốt được không?

**A:** Ở đây muốn nói đến chứng chỉ LP nhận được khi thêm thanh khoản. Thêm thanh khoản trên Orca nhận được NFT, hiện chưa hỗ trợ đốt (đốt pool); hiện có thể đốt LP của Raydium và Meteora.

### Q: Đốt pool rồi có rút thanh khoản được nữa không?

**A:** Không. Đốt pool xong là vĩnh viễn không rút được thanh khoản.

### Q: Thao tác đốt có hủy được không?

**A:** Không. Đốt xong token bị xóa vĩnh viễn, không khôi phục được.

### Q: Đốt có làm giá tăng ngay không?

**A:** Bản thân việc đốt không đảm bảo giá tăng, nhưng giảm nguồn cung có thể tạo hiệu ứng khan hiếm.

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
