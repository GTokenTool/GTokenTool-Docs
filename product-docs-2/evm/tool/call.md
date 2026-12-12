---
description: "Dán địa chỉ hợp đồng và ABI để đọc/ghi phương thức bất kỳ, một lần hoặc lặp lại."
---

# Công cụ gọi hợp đồng: dán ABI để đọc/ghi hợp đồng bất kỳ

Dán địa chỉ hợp đồng và ABI, trang tự liệt kê mọi phương thức đọc và ghi: phương thức đọc điền tham số là đọc trực tiếp, không cần ký; phương thức ghi đặt số lần và khoảng cách, điền 1 là gọi một lần, điền N là lặp tuần tự N lần.

## Chuẩn bị

1. Mở công cụ gọi hợp đồng: [https://www.gtokentool.com/tool/call?chainId=56](https://www.gtokentool.com/tool/call?chainId=56), chuyển thanh mạng sang chuỗi chứa hợp đồng.
2. Chuẩn bị địa chỉ hợp đồng và **ABI định dạng JSON**: tab Contract trên trình duyệt khối sao chép nguyên khối, đừng sửa tay định dạng.
3. Phương thức chỉ đọc không cần ví; phương thức ghi cần kết nối ví (xác nhận từng lệnh) hoặc điền khóa riêng cục bộ (không xác nhận từng lệnh), và đủ coin gốc trả Gas.

## Các bước thao tác

### 1. Điền địa chỉ hợp đồng và ABI, nhấp phân giải

Trong thẻ “Hợp đồng và ABI”điền địa chỉ, dán ABI, nhấp `Phân giải ABI`. Thành công thì bên dưới hiển thị `Phương thức đọc X · phương thức ghi Y`; hợp đồng đã phân giải được lưu vào danh sách “Hợp đồng đã lưu”trong trình duyệt, lần sau chọn trực tiếp.

<figure><img src="../../.gitbook/assets/en-tool-call-abi.png" alt=""><figcaption><p>Dán ABI để phân giải số phương thức đọc / ghi</p></figcaption></figure>

### 2. Chọn phương thức cần gọi

Thẻ “Chọn phương thức”chia hai nhóm đọc và ghi, nút hiển thị chữ ký đầy đủ, ví dụ `balanceOf(address)`, `transfer(address,uint256)`.

<figure><img src="../../.gitbook/assets/en-tool-call-methods.png" alt=""><figcaption><p>Phương thức chỉ đọc và ghi chia hai nhóm</p></figcaption></figure>

### 3. Điền tham số và đọc

Chọn phương thức chỉ đọc, điền tham số theo gợi ý (mảng cách nhau bằng dấu phẩy), nhấp `Đọc`. Kết quả hiện trong thẻ “Kết quả thực thi”: `Tổng 1 lần: thành công 1 · thất bại 0`, bên dưới là lần thứ mấy, trạng thái và giá trị trả về.

<figure><img src="../../.gitbook/assets/en-tool-call-read.png" alt=""><figcaption><p>Đọc balanceOf trả về giá trị uint256 gốc</p></figcaption></figure>

Giá trị trả về là giá trị on-chain gốc, chưa quy đổi theo độ chính xác: số dư ERC-20 phải tự chia `10^decimals`; số trong ảnh chia 10^18 mới ra số token.

### 4. Phương thức ghi: đặt số lần và khoảng cách

Chọn phương thức ghi sẽ hiện thẻ “Cách gọi”: `Số lần gọi` điền 1 là một lần, tối đa 50 lần; `Khoảng cách mỗi vòng (ms)` điền 0 là vòng trước xong bắt đầu ngay, tối đa 60000 ms. Cách ký chọn một — `Ví kết nối (xác nhận từng lệnh)` hoặc `Khóa riêng cục bộ (không xác nhận từng lệnh)`.

<figure><img src="../../.gitbook/assets/en-tool-call-loop.png" alt=""><figcaption><p>Phương thức ghi đặt được số lần, khoảng cách và cách ký</p></figcaption></figure>

Trước khi ghi có thể nhấp `Gọi tĩnh (không mất gas)` để chạy thử, nhận giá trị hoặc lý do thất bại cụ thể; xác nhận ổn rồi nhấp `Gửi giao dịch` hoặc `Lặp giao dịch N lần`. Giữa vòng lặp nhấp `Dừng` chỉ ảnh hưởng các vòng sau; giao dịch đã gửi không thu hồi được.

## Kết quả và lưu ý

* Mỗi vòng chờ biên lai vòng trước rồi mới gửi vòng sau, đúng thứ tự on-chain; một vòng thất bại mặc định dừng ngay, muốn chạy hết có thể chọn “tiếp tục sau khi một vòng thất bại”.
* Số lần tối đa 50, khoảng cách mỗi vòng tối đa 60000 ms; nhập quá phạm vi sẽ bị chặn khi bấm nút.
* Khóa riêng chỉ ký trong bộ nhớ trang hiện tại, không tải lên, không ghi lưu trữ cục bộ, làm mới trang là trống. Kịch bản lặp chỉ dùng ví tạm cho lần thao tác này.
* Khi tham số là phương thức `payable`, `coin gốc kèm mỗi vòng` sẽ gửi theo từng giao dịch; số lần × số tiền trừ từ số dư.
* Phương thức chỉ đọc cố định một lần, không có số lần/khoảng cách, cũng không tốn Gas.

## Câu hỏi thường gặp

### Q: Gọi được hợp đồng chưa công khai, chưa xác minh không?

**A:** Được. Công cụ chỉ dựa vào ABI, không yêu cầu hợp đồng đã xác minh; ABI không khớp phương thức thực tế thì gọi thất bại.

### Q: Vì sao kết quả đọc là một chuỗi số dài?

**A:** Đó là giá trị `uint256` gốc. Số dư, tổng cung… phải quy đổi theo độ chính xác token (thường 18 chữ số) mới ra số người đọc được.

### Q: Lặp 50 lần có gửi đồng thời không?

**A:** Không. Mỗi vòng chờ biên lai vòng trước rồi mới gửi, thực thi theo thứ tự nonce; khoảng cách dùng để điều khiển thời gian chờ giữa hai vòng.

### Q: Điền khóa riêng có bị tải lên không?

**A:** Không. Khóa riêng chỉ ký cục bộ trong trình duyệt, không tải lên, không ghi ra đĩa, làm mới hoặc đóng trang là mất; không dùng ví giữ số tiền lớn.
