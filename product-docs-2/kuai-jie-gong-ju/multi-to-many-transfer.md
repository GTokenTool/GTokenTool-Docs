---
description: "Mỗi ví gửi ứng với một địa chỉ nhận, ký cục bộ và gửi từng cặp; công cụ chuyển hàng loạt EVM."
---

# Chuyển nhiều-nhiều

Chuyển nhiều-nhiều không phải một ví gửi cho cả danh sách, mà là “ví gửi thứ 1 gửi địa chỉ thứ 1, ví thứ 2 gửi địa chỉ thứ 2”, ghép theo dòng. Mỗi cặp do ví nguồn tự ký gửi; có thể dùng cùng số tiền hoặc đặt riêng từng cặp và nhịp gửi. Phù hợp chia số dư trong nhiều ví theo danh sách.

## Chuẩn bị

1. Trang chuyển nhiều-nhiều: [https://www.gtokentool.com/sendertoken/many-to?chainId=56](https://www.gtokentool.com/sendertoken/many-to?chainId=56).
2. Khóa riêng các ví gửi, mỗi dòng một khóa. Mỗi ví để đủ “số chuyển + phí dịch vụ + Gas”.
3. Địa chỉ nhận, mỗi dòng một địa chỉ, số dòng phải bằng số khóa riêng: khóa dòng 1 ứng địa chỉ dòng 1.
4. Gửi token thì chuẩn bị địa chỉ hợp đồng ERC-20 / BEP-20; để trống là gửi coin chính của chuỗi.
5. Công cụ không cần kết nối ví trình duyệt, ký bằng khóa riêng bạn điền.
6. Phí dịch vụ thu theo “mỗi cặp ví”; trên BNB Chain trang hiển thị 0.0005 BNB / cặp. Đổi chuỗi thì tính theo coin chính chuỗi đó, lấy theo dòng phí cuối trang.

## Các bước thao tác

### 1. Điền khóa riêng gửi và địa chỉ nhận

Mở trang, xác nhận mạng ở góc phải trên là BNB Chain (cũng có thể vào bằng `?chainId=56`). Để trống địa chỉ token là gửi BNB; điền địa chỉ hợp đồng là gửi token tương ứng.

Bên trái “Địa chỉ gửi (khóa riêng)”mỗi dòng một khóa, bên phải “Địa chỉ nhận”mỗi dòng một địa chỉ, hai bên ghép theo dòng. Nhiều ví thì nhấp “Upload file ghép cặp”, CSV mỗi dòng một cặp “khóa riêng, địa chỉ nhận”, số tiền tùy chọn; không biết định dạng thì nhấp “Tải mẫu”.

Rời ô nhập sẽ tự loại trùng, bên dưới hiển thị “Ví gửi: N / Địa chỉ nhận: N”; hai số bằng nhau mới sang bước tiếp.

<figure><img src="../.gitbook/assets/en-mm-step1-pairs.png" alt=""><figcaption><p>Điền khóa riêng và địa chỉ nhận theo dòng rồi nhấp “Tiếp theo”(khóa riêng trong ảnh đã che)</p></figcaption></figure>

### 2. Chọn chế độ số tiền và khoảng cách gửi

Nhấp “Tiếp theo”vào trang “Xác nhận”. Bốn số ở đầu cho tổng quan: tài sản, số cặp, tổng chuyển, Gas dự kiến.

* **Số tiền chuyển**: cố định, toàn bộ số dư, giữ lại số dư cố định, ngẫu nhiên trong khoảng, tùy chỉnh từng dòng. Chọn “Toàn bộ số dư”thì coin gốc trừ phí dịch vụ và Gas trước rồi mới chuyển; chọn “Tùy chỉnh từng dòng”thì điền cột “Số lượng”từng dòng.
* **Khoảng cách gửi**: không khoảng cách, cố định, ngẫu nhiên. Không khoảng cách thì mỗi lô tối đa 5 ví nguồn song song; đặt khoảng cách thì chờ lệnh trước xác nhận mới gửi lệnh sau.

Bảng liệt kê từng cặp “Ví gửi / số dư / địa chỉ nhận / số lượng”; cặp không đủ chuyển, phí dịch vụ và Gas sẽ đánh đỏ số lượng, bên dưới ghi lý do; nhấp biểu tượng làm mới cạnh “Số dư”để đọc lại.

<figure><img src="../.gitbook/assets/en-mm-step2-confirm.png" alt=""><figcaption><p>Trang xác nhận: chế độ số tiền, khoảng cách gửi và bảng kiểm tra từng cặp</p></figcaption></figure>

### 3. Kiểm tra phí dịch vụ rồi gửi

Cuối trang ghi phí dịch vụ chuỗi hiện tại, ví dụ trên BNB Chain “Phí: 0.0005 BNB / cặp ví”, 3 cặp là 0.0015 BNB. Xác nhận đúng rồi nhấp “Gửi giao dịch”.

Khi gửi, khóa riêng ví nguồn ký cục bộ rồi phát trực tiếp, không cần bấm xác nhận từng lệnh trong ví trình duyệt. Giữa chừng có thể nhấp “Dừng”, chỉ dừng các cặp sau; cặp thất bại có thể thử lại riêng, kết quả xuất CSV để đối soát.

<figure><img src="../.gitbook/assets/en-mm-fee.png" alt=""><figcaption><p>Phí dịch vụ mỗi cặp ghi cuối trang, kiểm tra lại trước khi gửi</p></figcaption></figure>

## Kết quả và lưu ý

* Mỗi cặp chuyển tài sản cho người nhận trước, rồi trả một lệnh phí dịch vụ riêng (chuỗi phí 0 thì chỉ có lệnh chuyển); Gas hai lệnh do ví nguồn chịu.
* Phí dịch vụ chưa trả thành công mà coin đã gửi đi: bảng kết quả đánh dấu “phí dịch vụ chưa gửi”, chỉ cần trả bổ sung lệnh đó, đừng gửi lại cả cặp.
* Cùng một ví gửi không được xuất hiện hai lần, song song sẽ đụng nonce. Một ví gửi nhiều địa chỉ thì dùng chuyển hàng loạt thường.
* Gửi ERC-20 không cần approve; token do ví nguồn chuyển trực tiếp cho người nhận.
* Khóa riêng chỉ nằm trong bộ nhớ tab hiện tại để ký cục bộ, không tải lên, không ghi vào bản nháp biểu mẫu.
* Coin gốc chọn “Toàn bộ số dư”sẽ chừa chỗ cho phí dịch vụ và Gas, không rút sạch ví đến mức không gửi được.

## Câu hỏi thường gặp

### Q: Khác gì chuyển hàng loạt thường?

**A:** Chuyển hàng loạt thường là một ví gửi nhiều địa chỉ; chuyển nhiều-nhiều là mỗi ví gửi chỉ ứng với một địa chỉ nhận riêng, nguồn tiền mỗi lệnh khác nhau.

### Q: Khóa riêng có bị tải lên hay lưu không?

**A:** Không. Khóa riêng chỉ ở bộ nhớ tab hiện tại để ký cục bộ, không tải lên máy chủ, không lưu vào bản nháp biểu mẫu.

### Q: Gửi USDT có cần approve trước không?

**A:** Không. Token do ví nguồn chuyển trực tiếp cho người nhận, không xin approve; mỗi ví nguồn để đủ coin chính chuỗi trả phí dịch vụ và Gas.

### Q: Một lệnh giữa chừng thất bại có ảnh hưởng ví khác không?

**A:** Không. Các cặp khác tiếp tục gửi; bảng kết quả hiển thị riêng thành công, thất bại, chưa xử lý; nhấp thử lại chỉ gửi bù cặp chưa xong, không gửi lại cặp đã thành công.

### Q: Phí dịch vụ tính thế nào?

**A:** Thu theo cặp, không giảm theo số lượng địa chỉ: trên BNB Chain 0.0005 BNB / cặp ví, thêm Gas hai lệnh mỗi cặp do ví nguồn trả.

### Q: Hỗ trợ những chuỗi nào?

**A:** Mọi chuỗi EVM chuyển được trong menu mạng góc phải trên: BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, X Layer… Phí dịch vụ mỗi chuỗi tính theo coin chính chuỗi đó, đổi chuỗi thì lấy theo dòng phí cuối trang.
