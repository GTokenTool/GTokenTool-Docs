---
description: "Khóa token ERC-20 đến thời điểm chỉ định, hết hạn mở khóa lấy lại; hỗ trợ gia hạn và khóa thêm."
---

# Tạo khóa token

Khóa token là đưa một lượng token nhất định vào hợp đồng khóa, trước thời điểm mở khóa không ai rút trước được. Thường dùng cho phần chia đội ngũ, quỹ cộng đồng, hạn mức nhà đầu tư… là những cam kết cần công khai.

Bản ghi khóa ghi trên chuỗi, cộng đồng có thể kiểm tra trên trình duyệt khối. Hết hạn thì vào [Lịch sử khóa của tôi](https://www.gtokentool.com/lockrecords?chainId=56) mở khóa để lấy lại.

## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), trong ví có coin gốc trả Gas.
2. Token ERC-20 cần khóa và số dư đủ cho lượng khóa.
3. Một thời điểm mở khóa trong tương lai.

{% hint style="warning" %}
Nếu token có thuế chuyển khoản, chia thưởng (gồm chia thưởng LP) hoặc giới hạn nắm tối đa mỗi địa chỉ, hãy thêm địa chỉ hợp đồng khóa của mạng hiện tại vào danh sách trắng hoặc danh sách loại trừ trước. Nếu không, chuyển khoản khóa có thể bị thuế, chia thưởng bất thường hoặc vượt giới hạn nắm khiến khóa thất bại.
{% endhint %}

Trang hiển thị địa chỉ hợp đồng khóa của mạng hiện tại; địa chỉ khác nhau theo mạng.

## Các bước thao tác

### 1. Kết nối ví và chọn mạng

Mở [https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56), kết nối ví và chọn mạng.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Chọn Injected khi kết nối ví</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-tokenlock-form.png" alt=""><figcaption><p>Điền tham số khóa token</p></figcaption></figure>

### 2. Điền thông tin khóa

* **Địa chỉ token**: địa chỉ hợp đồng ERC-20 cần khóa. Điền vào sẽ đọc tên, ký hiệu, độ chính xác và số dư ví.
* **Lượng khóa**: số token khóa, không vượt số dư ví. Nút `Tối đa` bên cạnh điền toàn bộ số dư.
* **Thời điểm mở khóa**: phải là thời gian tương lai, đến hạn mới mở được.
* **Tên khóa**: ghi vào hợp đồng, có thể để trống, ví dụ “Khóa đội ngũ”, tối đa 200 ký tự.

<figure><img src="../.gitbook/assets/en-lock2-token-form-2026-12.png" alt=""><figcaption><p>Điền địa chỉ token, lượng khóa, thời điểm mở và tên khóa</p></figcaption></figure>

### 3. Gửi

Lần đầu khóa cần approve token cho hợp đồng khóa; hạn mức approve đủ thì bỏ qua approve và khóa luôn.

<figure><img src="../.gitbook/assets/en-lock2-token-submit-2026-12.png" alt=""><figcaption><p>Nhấp “Xác nhận khóa”, hoàn tất approve và khóa trong ví</p></figcaption></figure>

Nhấp `Xác nhận khóa`, hoàn tất approve và giao dịch khóa trong ví. Thành công thì thấy bản ghi khóa trong [Lịch sử khóa của tôi](https://www.gtokentool.com/lockrecords?chainId=56).

## Kết quả và lưu ý

* Trong [Lịch sử khóa của tôi](https://www.gtokentool.com/lockrecords?chainId=56) xem được lượng đang khóa, có thể mở, đã mở và thời điểm mở.
* Hết hạn nhấp `Mở khóa` để lấy lại token.
* Chưa hết hạn vẫn có thể:
  * `Tăng thời gian khóa`: đổi thời điểm mở sang muộn hơn;
  * `Khóa thêm`: thêm token. Hợp đồng chỉ hỗ trợ tăng lượng khóa, không hỗ trợ giảm.

Chi tiết thao tác xem [Lịch sử khóa: mở, gia hạn và khóa thêm](lock-records.md).

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Tạo xong xem được trong “Lịch sử khóa của tôi”</p></figcaption></figure>

## Câu hỏi thường gặp

### Q: Khóa rồi có mở sớm được không?

**A:** Không. Thời điểm mở ghi trong hợp đồng khóa, trước hạn không ai rút trước được — đây chính là điều làm khóa có sức thuyết phục với cộng đồng.

### Q: Thời gian khóa sửa được không?

**A:** Chỉ kéo dài, không đẩy sớm. Trong “Lịch sử khóa của tôi”nhấp “Tăng thời gian khóa”và chọn thời điểm muộn hơn.

### Q: Khóa nhiều lần được không?

**A:** Được. Mỗi lần khóa tạo một bản ghi riêng; cũng có thể nhấp “Khóa thêm”trên bản ghi có sẵn để thêm lượng.

### Q: Dữ liệu khóa có công khai không?

**A:** Có. Địa chỉ hợp đồng khóa, thời điểm mở và lượng khóa đều ghi trên chuỗi, cộng đồng kiểm tra được trên trình duyệt khối.

### Q: Vì sao nhắc token có thuế hoặc chia thưởng phải thêm danh sách trắng trước?

**A:** Vì hợp đồng khóa được coi là một địa chỉ thường nhận token. Nếu token trừ thuế, chia thưởng hoặc giới hạn nắm mỗi địa chỉ khi chuyển khoản, việc khóa có thể bị thuế, chia thưởng bất thường hoặc thất bại. Thêm hợp đồng khóa vào danh sách trắng hoặc loại trừ rồi mới khóa.

### Q: Quên thời điểm mở thì sao?

**A:** Kết nối ví đã khóa, mở [Lịch sử khóa của tôi](https://www.gtokentool.com/lockrecords?chainId=56); mỗi bản ghi hiển thị thời điểm mở và trạng thái hiện tại.
