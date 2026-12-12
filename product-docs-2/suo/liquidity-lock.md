---
description: "Khóa chứng chỉ thanh khoản DEX (token LP), công khai cam kết thanh khoản, hết hạn mở khóa lấy lại."
---

# Khóa thanh khoản (LP Lock)

Khóa thanh khoản là khóa token LP (chứng chỉ thanh khoản) của DEX. LP bị khóa thì trước khi hết hạn không ai rút pool được, dự án dùng cách này công khai cam kết thanh khoản với cộng đồng.

Khóa chính token LP chứ không phải hai tài sản trong pool; trong thời gian khóa người dùng vẫn mua bán bình thường, chỉ là thanh khoản không bị rút đi.

## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), trong ví có coin gốc trả Gas.
2. Bể thanh khoản đã tạo và token LP tương ứng.
3. Một thời điểm mở khóa trong tương lai.

{% hint style="warning" %}
Nếu token có thuế chuyển khoản, chia thưởng (gồm chia thưởng LP) hoặc giới hạn nắm tối đa mỗi địa chỉ, hãy thêm địa chỉ hợp đồng khóa của mạng hiện tại vào danh sách trắng hoặc danh sách loại trừ trước. Nếu không, chuyển khoản khóa có thể bị thuế, chia thưởng bất thường hoặc vượt giới hạn nắm khiến khóa thất bại.
{% endhint %}

## Các bước thao tác

### 1. Kết nối ví và chọn mạng

Mở [https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56), kết nối ví và chọn mạng.

Nếu vào từ lối thanh khoản trong bảng điều khiển token, trang tự điền sẵn địa chỉ token LP của pool hiện tại, có thể bỏ qua bước 2 và làm bước 3.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Chọn Injected khi kết nối ví</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-lplock-form.png" alt=""><figcaption><p>Chọn cặp giao dịch và phân giải địa chỉ token LP</p></figcaption></figure>

### 2. Phân giải địa chỉ token LP

* **Route DEX**: chọn DEX đã dùng khi tạo thanh khoản, ví dụ PancakeSwap V2.
* **Địa chỉ token / địa chỉ token cặp**: điền hai token của cặp. Có thể chọn coin bể gốc thường dùng hoặc dán địa chỉ token bất kỳ.
* Nhấp `Phân giải địa chỉ LP`, trang suy ra địa chỉ token LP từ factory của DEX đã chọn và hiển thị tên, độ chính xác.

Cũng có thể chuyển sang chế độ thủ công, điền trực tiếp địa chỉ hợp đồng token LP.

### 3. Điền tham số khóa

* **Lượng khóa (token LP)**: số token LP khóa, không vượt số dư ví.
* **Thời điểm mở khóa**: phải là thời gian tương lai.
* **Tên khóa**: ghi vào hợp đồng, có thể để trống, ví dụ “Khóa thanh khoản 2 năm”.

<figure><img src="../.gitbook/assets/en-lock2-lp-form-2026-12.png" alt=""><figcaption><p>Chọn cặp, phân giải LP và điền tham số khóa</p></figcaption></figure>

### 4. Gửi

Lần đầu khóa cần approve token LP cho hợp đồng khóa; hạn mức approve đủ thì bỏ qua approve.

Nhấp `Xác nhận khóa thanh khoản`, hoàn tất approve và giao dịch khóa trong ví. Thành công thì thấy bản ghi LP trong [Lịch sử khóa của tôi](https://www.gtokentool.com/lockrecords?chainId=56).

<figure><img src="../.gitbook/assets/en-lock2-lp-submit-2026-12.png" alt=""><figcaption><p>Kiểm tra đúng rồi nhấp “Gửi”, approve và khóa trong ví</p></figcaption></figure>

## Kết quả và lưu ý

* Trong [Lịch sử khóa của tôi](https://www.gtokentool.com/lockrecords?chainId=56), khóa token và khóa LP cùng liệt kê; xem được lượng khóa, đã mở, thời điểm mở và trạng thái.
* Hết hạn nhấp `Mở khóa` để lấy lại token LP.
* Chưa hết hạn có thể `Tăng thời gian khóa` hoặc `Khóa thêm`; hợp đồng không hỗ trợ giảm lượng khóa.
* Khóa không ảnh hưởng giao dịch; người dùng vẫn mua bán bình thường, chỉ là thanh khoản của pool không rút được trước khi hết hạn.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Tạo xong xem được trong “Lịch sử khóa của tôi”</p></figcaption></figure>

## Câu hỏi thường gặp

### Q: Khóa token hay BNB?

**A:** Khóa token LP. Token LP đại diện phần của bạn trong pool; khóa nó tức là khóa tỷ lệ thanh khoản tương ứng.

### Q: Khóa thanh khoản có ảnh hưởng giao dịch người dùng không?

**A:** Không. Người dùng vẫn mua bán bình thường; chỉ là dự án không rút được phần thanh khoản bị khóa trước khi mở.

### Q: Mở sớm được không?

**A:** Không. Thời điểm mở ghi trong hợp đồng, trước hạn không rút trước được.

### Q: Thời gian khóa sửa được không?

**A:** Chỉ kéo dài, không sớm hơn. Trong “Lịch sử khóa của tôi”nhấp “Tăng thời gian khóa”.

### Q: Vì sao không phân giải được địa chỉ LP?

**A:** Trước hết xác nhận chọn đúng DEX, hai địa chỉ token đúng và cặp này thực sự đã tạo thanh khoản trên DEX đó. Phân giải thất bại cũng có thể chuyển sang điền tay địa chỉ token LP.

### Q: Quên thời điểm mở thì sao?

**A:** Kết nối ví đã khóa, mở [Lịch sử khóa của tôi](https://www.gtokentool.com/lockrecords?chainId=56); mỗi bản ghi hiển thị thời điểm mở và trạng thái hiện tại.
