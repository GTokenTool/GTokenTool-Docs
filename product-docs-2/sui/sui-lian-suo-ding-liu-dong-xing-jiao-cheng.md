---
description: "Khóa thanh khoản trên Sui: gửi LP token vào địa chỉ hố đen để khóa vĩnh viễn."
---

# Hướng dẫn khóa thanh khoản trên chuỗi Sui

Cách khóa thanh khoản là gửi LP token của pool vào địa chỉ hố đen, để sau này không ai lấy lại được, qua đó chứng minh với cộng đồng rằng thanh khoản sẽ không bị rút đi. Hướng dẫn này làm mẫu bằng cách gửi trực tiếp từ ví; trước khi thao tác hãy chắc chắn đúng mạng và số dư ví đủ trả Gas.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài và sao lưu ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Trong ví có LP token cần khóa (token mới nhận được sau khi thêm thanh khoản).
3. Trong ví có đủ SUI để trả Gas.
4. Xác nhận địa chỉ hố đen: `0x0000000000000000000000000000000000000000000000000000000000000000`

## Các bước thao tác

### 1. Mở ví và chọn gửi

Mở ví, nhấp `send`, tìm LP token nhận được sau khi thêm thanh khoản.

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. Chọn LP token cần gửi

Chọn LP token muốn khóa, nhấp `Next Step`.

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. Điền địa chỉ hố đen

Điền địa chỉ hố đen vào ô địa chỉ người nhận (xem phần Chuẩn bị), nhấp `Next Step`.

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. Chọn số lượng và xác nhận

Chọn số lượng cần gửi (tức tỷ lệ thanh khoản được khóa), nhấp `confirm` rồi xác nhận giao dịch trong ví.

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Lưu ý: thao tác này không thể hoàn tác.** LP token đã gửi vào địa chỉ hố đen sẽ vĩnh viễn không lấy lại được.
{% endhint %}

## Kết quả và lưu ý

* Giao dịch xác nhận, LP token vào địa chỉ hố đen, thanh khoản được khóa vĩnh viễn.
* Khóa là **không thể hoàn tác**, hãy xác nhận đúng token và số lượng rồi mới ký.
* Địa chỉ hố đen là địa chỉ toàn số 0, không private key nào kiểm soát được; hãy kiểm tra địa chỉ thật kỹ.
* Khóa chỉ ảnh hưởng đến quyền sở hữu LP token, không làm thay đổi khả năng giao dịch của pool.

## Câu hỏi thường gặp

### Q: Khóa xong có mở lại được không?

**A:** Không. Địa chỉ hố đen không có private key tương ứng, gửi đi là vĩnh viễn không lấy lại được.

### Q: Kiểm soát tỷ lệ khóa thế nào?

**A:** Bằng số lượng gửi: gửi toàn bộ LP token là khóa 100%, gửi một phần là khóa đúng tỷ lệ tương ứng.

### Q: Khóa xong pool còn giao dịch được không?

**A:** Được. Khóa chỉ hạn chế việc đổi LP token trở lại, không ảnh hưởng đến việc hoán đổi bình thường của pool.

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
