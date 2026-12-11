# Hướng dẫn phát hành Tron một cú nhấp

Công cụ phát hành token trên Tron của GTokenTool dùng để phát hành token TRC-20 chuẩn hoặc TRC-20 có thuế trên TRON: điền tên, ký hiệu, độ chính xác, tổng cung và địa chỉ quản trị, ký triển khai bằng ví, không cần viết code.

Phí triển khai nền tảng cố định **500 TRX**. Năng lượng cần cho việc phát hành được thuê tự động theo giá thị trường ngay khi nhấp tạo, không cần stake trước: token chuẩn cần khoảng **720,000** năng lượng, token có thuế khoảng **950,000** năng lượng, trang sẽ hiển thị tổng dự kiến theo báo giá thời gian thực.

## Video hướng dẫn

{% embed url="https://youtu.be/MRlMsS9LBxg" %}

## Chuẩn bị

1. TronLink, hoặc bất kỳ ví trình duyệt nào inject đối tượng TRON.
2. Trong ví có đủ TRX: phí nền tảng 500 TRX + tiền thuê năng lượng + một ít băng thông, số cụ thể lấy theo báo giá trên trang.
3. Chuẩn bị tên, ký hiệu, độ chính xác và tổng cung; độ chính xác là số nguyên 0–18, mặc định 6.
4. Chọn mạng 「Mạng chính thức」. Muốn làm quen trước có thể chuyển sang testnet, nhưng token phát hành trên testnet không có giá trị và không cùng một sổ cái với mainnet.

## Các bước thao tác

### 1. Mở trang phát hành và kết nối ví

Mở trang: [https://tron.gtokentool.com/createToken](https://tron.gtokentool.com/createToken)

Trước tiên kiểm tra góc phải trên xem mạng là 「Mạng chính thức」, rồi nhấp 「Kết nối ví」, chọn TronLink trong cửa sổ ví và cấp quyền. Khối 「Phương án năng lượng」ở đầu trang hiển thị năng lượng và băng thông của địa chỉ hiện tại; không có năng lượng cũng không cần stake trước, khi nhấp 「Bắt đầu tạo」hệ thống sẽ tự thuê phần còn thiếu theo giá thị trường.

<figure><img src="../.gitbook/assets/en-tron2-create-connect.png" alt="Kết nối ví"><figcaption><p>Kiểm tra mạng ở góc phải trên và kết nối ví</p></figcaption></figure>

### 2. Chọn loại token

Trang có hai loại hợp đồng TRC-20:

* **Token chuẩn**: TRC-20 thông thường, chuyển khoản không bị trừ thuế, triển khai cần khoảng 720,000 năng lượng.
* **Token có thuế**: mỗi lần chuyển bị trừ phí thị trường và phí đốt, hai tỷ lệ được điền khi triển khai (mỗi loại 0–100) và không sửa được sau đó; phần đốt được chuyển vào `0xdead`. Triển khai cần khoảng 950,000 năng lượng.

Chỉ cần một token thông thường thì chọn token chuẩn.

<figure><img src="../.gitbook/assets/en-tron2-create-type.png" alt="Chọn loại token"><figcaption><p>Chọn token chuẩn hoặc token có thuế</p></figcaption></figure>

### 3. Điền thông tin token

* **Tên đầy đủ của token**: tên đầy đủ, ví dụ `GToken`.
* **Ký hiệu token**: ký hiệu hiển thị trên ví và trang giá, ví dụ `GT`.
* **Độ chính xác**: số nguyên từ 0 đến 18, mặc định 6.
* **Tổng cung**: mint một lần toàn bộ cho địa chỉ quản trị khi triển khai, hợp đồng không có hàm mint thêm nên tổng cung không đổi sau khi triển khai.
* **Địa chỉ quản trị**: điền địa chỉ ví sẽ giữ token, thường là ví đang kết nối. Địa chỉ này được ghi là owner của hợp đồng, chỉ giữ hai quyền chuyển quyền (transferOwnership) và từ bỏ quyền (renounceOwnership), không có lối vào tạm dừng, danh sách đen hay đổi thuế suất.

<figure><img src="../.gitbook/assets/en-tron2-create-fields.png" alt="Điền thông tin token"><figcaption><p>Điền thông tin token</p></figcaption></figure>

### 4. Kiểm tra phí và tạo

Cuối biểu mẫu hiển thị thời gian thực chi phí của lần triển khai này:

* **Phí triển khai**: cố định 500 TRX, do hợp đồng nền tảng thu.
* **Tiền thuê năng lượng**: năng lượng cần cho việc phát hành được thuê tự động theo giá thị trường thời gian thực, token chuẩn từ khoảng 63 TRX, token có thuế cao hơn, lấy theo báo giá trên trang.
* **Băng thông**: dự phòng thêm một ít TRX để trả phí đốt băng thông.

Xác nhận tổng 「Dự kiến cần」nằm trong số dư ví, nhấp 「Bắt đầu tạo」, kiểm tra giao dịch trong cửa sổ TronLink và xác nhận. Sau khi lên chuỗi, trang sẽ hiển thị địa chỉ hợp đồng của token mới cùng mã nguồn hợp đồng dùng cho lần triển khai này.

<figure><img src="../.gitbook/assets/en-tron2-create-fee.png" alt="Kiểm tra phí và tạo"><figcaption><p>Kiểm tra phí rồi nhấp 「Bắt đầu tạo」</p></figcaption></figure>

### 5. Khi cần công khai mã nguồn (không bắt buộc)

Trang cung cấp đúng bản mã Solidity dùng khi triển khai (Solidity v0.8.6, bật optimizer, 200 vòng, giấy phép MIT). Gửi mã này lên TronScan để xác minh là có thể đánh dấu hợp đồng là mã nguồn mở; các bước cụ thể xem hướng dẫn 「Công khai source token」.

{% hint style="info" %}
Tiền thuê năng lượng thay đổi theo thị trường, trước khi gửi hãy lấy tổng 「Dự kiến cần」hiển thị trên trang làm chuẩn.
{% endhint %}

## Kết quả và lưu ý

* Trang hiển thị địa chỉ hợp đồng và tra được trên [TronScan](https://tronscan.org) là triển khai thành công.
* Tổng cung được mint một lần khi triển khai, sau đó không mint thêm được.
* Phí thị trường và phí đốt của token có thuế được cố định khi triển khai, sau đó không sửa được; phần đốt chuyển vào `0xdead`.
* Owner chỉ có hai quyền chuyển quyền và từ bỏ quyền, không có lối vào tạm dừng, danh sách đen hay đổi thuế suất.
* Testnet và mainnet là hai chuỗi độc lập, token phát hành trên testnet không xuất hiện trên mainnet.

## Câu hỏi thường gặp

### Q: Phát hành có cần stake năng lượng trước không?

**A:** Không. Khi nhấp 「Bắt đầu tạo」hệ thống tự thuê phần năng lượng còn thiếu theo giá thị trường, ví chỉ cần đủ TRX trả phí nền tảng, tiền thuê và băng thông.

### Q: Phát hành cần chuẩn bị tổng cộng bao nhiêu TRX?

**A:** Phí nền tảng cố định 500 TRX, cộng tiền thuê năng lượng và một ít băng thông. Trang hiển thị tổng 「Dự kiến cần」, không có mức TRX cố định.

### Q: Triển khai xong có mint thêm được không?

**A:** Không. Cả token chuẩn và token có thuế đều chỉ mint toàn bộ cung trong constructor, hợp đồng không có hàm mint.

### Q: Nên chọn token chuẩn hay token có thuế?

**A:** Không cần thuế chuyển khoản thì chọn token chuẩn. Cần trừ phí thị trường và phí đốt mỗi lần chuyển thì chọn token có thuế; hai tỷ lệ điền khi triển khai và không sửa được sau đó.

### Q: Làm sao để hợp đồng công khai trên TronScan?

**A:** Dùng mã Solidity trang cung cấp (v0.8.6, optimizer 200 vòng, giấy phép MIT) gửi lên TronScan để xác minh, xác minh xong hợp đồng sẽ hiển thị là mã nguồn mở.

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
