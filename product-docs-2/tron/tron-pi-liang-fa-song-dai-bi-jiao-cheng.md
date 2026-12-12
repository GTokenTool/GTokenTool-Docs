# Hướng dẫn gửi token hàng loạt trên Tron

Công cụ gửi hàng loạt của GTokenTool dùng để gửi TRX hoặc token TRC-20 từ **một ví** đến nhiều địa chỉ: dán hoặc tải danh sách địa chỉ và số lượng, kiểm tra rồi ký một lần là gửi theo lô. Phù hợp airdrop, chia thưởng và chuyển nhiều địa chỉ.

Phí dịch vụ nền tảng là **30 TRX / lô**, mỗi lô tối đa **200** địa chỉ, không tính theo địa chỉ; năng lượng mạng tính riêng. TRX và mọi token TRC-20 dùng chung một quy trình.

## Video hướng dẫn

{% embed url="https://youtu.be/DQ1YmRUB7MM" %}

## Chuẩn bị

1. TronLink, hoặc bất kỳ ví trình duyệt nào inject đối tượng TRON.
2. TRX hoặc token TRC-20 cần gửi, cùng danh sách nhận; danh sách chỉ cần hai cột: địa chỉ, số lượng.
3. Trong ví để đủ TRX: mỗi lô 30 TRX phí dịch vụ, cộng năng lượng mạng; danh sách quá 200 địa chỉ sẽ được chia thành nhiều lô.
4. Chọn mạng “Mạng chính thức”. Hợp đồng gửi hàng loạt chỉ triển khai trên mainnet, trên testnet tính năng này đóng.

## Các bước thao tác

### 1. Mở trang gửi hàng loạt và kết nối ví

Mở trang: [https://tron.gtokentool.com/batchSender](https://tron.gtokentool.com/batchSender)

Nhấp “Kết nối ví”ở góc phải trên và cấp quyền cho TronLink, mạng giữ ở “Mạng chính thức”.

<figure><img src="../.gitbook/assets/en-tron2-batch-connect.png" alt="Kết nối ví"><figcaption><p>Kiểm tra mạng ở góc phải trên và kết nối ví</p></figcaption></figure>

### 2. Chọn tài sản cần airdrop

* **Để trống địa chỉ token**: gửi TRX gốc.
* **Điền địa chỉ hợp đồng TRC-20**: gửi token đó. Lần gửi đầu tiên cần cấp quyền tổng tiền của lô cho hợp đồng hàng loạt, sau đó một lần gọi sẽ chuyển số tiền của bạn đi từng khoản, không phải ký cho từng địa chỉ.

<figure><img src="../.gitbook/assets/en-tron2-batch-asset.png" alt="Chọn tài sản airdrop"><figcaption><p>Để trống để gửi TRX, điền địa chỉ hợp đồng để gửi TRC-20</p></figcaption></figure>

### 3. Chuẩn bị danh sách nhận

Hỗ trợ hai cách:

* Dán trực tiếp vào ô nhập, mỗi dòng một địa chỉ.
* Tải tệp CSV, TXT hoặc XLSX. Bảng chỉ cần hai cột: địa chỉ, số lượng; định dạng `.xls` cũ không được hỗ trợ, hãy lưu lại thành `.xlsx` hoặc CSV.

Trang có mẫu danh sách để tải về. Trước khi tính tổng, địa chỉ trùng được tự động gộp thành một khoản và liệt kê trên trang.

<figure><img src="../.gitbook/assets/en-tron2-batch-address.png" alt="Chuẩn bị danh sách nhận"><figcaption><p>Dán danh sách hoặc tải CSV / TXT / XLSX</p></figcaption></figure>

### 4. Đặt số lượng

Điền xong danh sách thì đặt số lượng, có hai cách:

* **Số lượng đồng nhất**: mọi địa chỉ cùng một số, nhập rồi nhấp “Áp dụng cho tất cả”.
* **Ngẫu nhiên trong khoảng**: cho giá trị nhỏ nhất và lớn nhất, phân ngẫu nhiên theo từng dòng, giữ tối đa 6 chữ số thập phân.

Số lượng phải khớp số chữ số thập phân của token.

<figure><img src="../.gitbook/assets/en-tron2-batch-amount.png" alt="Đặt số lượng"><figcaption><p>Số lượng đồng nhất hoặc ngẫu nhiên trong khoảng</p></figcaption></figure>

### 5. Kiểm tra bản xem trước và phí

“Xem trước ghép cặp”liệt kê từng dòng địa chỉ đi kèm số lượng, hãy kiểm tra từng dòng trước khi gửi.

Chi phí gồm hai phần:

* **Phí dịch vụ**: mỗi lô tối đa 200 địa chỉ, cố định 30 TRX.
* **Năng lượng mạng**: ước tính theo từng dòng bằng dry-run trên chuỗi, không có dữ liệu thì lấy 32,000 năng lượng làm mức sàn, cộng thêm 10% dự phòng.

Danh sách quá 200 địa chỉ sẽ tự cắt thành các lô liên tiếp, mỗi lô thu 30 TRX.

<figure><img src="../.gitbook/assets/en-tron2-batch-fee.png" alt="Kiểm tra xem trước và phí"><figcaption><p>Kiểm tra xem trước ghép cặp và phí rồi nhấp “Bắt đầu airdrop”</p></figcaption></figure>

### 6. Ký và gửi

Một danh sách chỉ cần xác nhận ký một lần. Nhấp “Bắt đầu airdrop”và xác nhận trong cửa sổ TronLink; góc phải dưới trang hiển thị tiến độ gửi và trạng thái giao dịch, xong có thể đối chiếu kết quả từng dòng.

{% hint style="info" %}
Khi gửi TRC-20, chỉ tổng tiền của lô này được cấp quyền cho hợp đồng hàng loạt, không đụng tới các khoản khác trong ví.
{% endhint %}

## Kết quả và lưu ý

* Trang báo thành công, và tra được trên [TronScan](https://tronscan.org) bằng mã giao dịch hoặc địa chỉ nhận, nghĩa là lô đó đã lên chuỗi.
* Mỗi lô tối đa 200 địa chỉ; danh sách dài hơn sẽ chia nhiều lô, mỗi lô thu 30 TRX.
* Địa chỉ trùng được tự động gộp trước khi tính tổng, tránh chuyển hai lần cho cùng một người.
* Gửi hàng loạt chỉ hỗ trợ mainnet, testnet không mở tính năng này.
* Năng lượng mạng ước tính bằng dry-run; mức tiêu thụ thực tế lấy theo on-chain.

## Câu hỏi thường gặp

### Q: Gửi hàng loạt có tính phí theo địa chỉ không?

**A:** Không theo địa chỉ. Một lô tối đa 200 địa chỉ thu 30 TRX, cộng năng lượng mạng của lô giao dịch đó; gửi thêm lô nữa thì thu thêm 30 TRX.

### Q: Địa chỉ trùng trong danh sách được xử lý thế nào?

**A:** Được gộp thành một khoản trước khi tính tổng, và kết quả gộp được liệt kê trên trang.

### Q: Một lần gửi được tối đa bao nhiêu địa chỉ?

**A:** 200 địa chỉ mỗi lô. Danh sách dài hơn sẽ tự cắt thành các lô liên tiếp, mỗi lô tính 30 TRX.

### Q: Vì sao testnet không gửi hàng loạt được?

**A:** Hợp đồng hàng loạt chỉ được triển khai và cấu hình trên mainnet, trên testnet tính năng này đóng.

### Q: Có phải đưa private key cho nền tảng không?

**A:** Không. Sau khi kết nối ví, chính ví của bạn ký, nền tảng không lưu private key.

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
