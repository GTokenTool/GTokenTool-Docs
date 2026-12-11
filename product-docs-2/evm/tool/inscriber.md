---
description: "Ghi text hoặc dữ liệu hex vào calldata giao dịch: một ví hoặc nhiều ví hàng loạt."
---

# Inscription EVM: ghi chuỗi vào dữ liệu giao dịch

Inscription không gọi hợp đồng mint mà đặt nguyên một đoạn text UTF-8 hoặc dữ liệu hex vào calldata giao dịch, gửi cho chính ví hiện tại, kèm 0 coin gốc. Giao dịch thành công chỉ nghĩa là dữ liệu đã lên chuỗi; inscription có hợp lệ hay không do Indexer của giao thức tương ứng quyết định.

## Chuẩn bị

1. Mở công cụ inscription: [https://www.gtokentool.com/tool/inscriber?chainId=56](https://www.gtokentool.com/tool/inscriber?chainId=56), chuyển thanh mạng sang chuỗi cần ghi dữ liệu.
2. Chuẩn bị nội dung: text thường, JSON kiểu BSC-20 hoặc calldata hex trực tiếp. Mỗi bản tối đa 64 KB, nội dung càng dài càng tốn Gas.
3. Inscription một ví chỉ cần kết nối ví; nhiều ví hàng loạt cần nhập hoặc tạo ví trong két an toàn cục bộ trước. Chi phí chỉ là Gas on-chain, không thu phí dịch vụ nền tảng.

## Các bước thao tác

### 1. Chọn mẫu hoặc nhập nội dung

Góc phải thẻ 「Dữ liệu inscription」chuyển `Chế độ text` / `Hex`; trong `Mẫu inscription` chọn 「Text chung · Raw」「Mẫu BSC-20 Mint」「JSON tùy chỉnh」, nhấp `Điền mẫu` sẽ ghi vào ô nội dung rồi sửa theo nhu cầu. Dưới ô nhập hiển thị số byte theo thời gian thực, ví dụ `59 bytes · tối đa 64 KB/bản`.

<figure><img src="../../.gitbook/assets/en-tool-ins-data.png" alt=""><figcaption><p>Điền mẫu hoặc viết tay, bên dưới hiển thị số byte</p></figcaption></figure>

Trang mã hóa nguyên UTF-8, không đổi thứ tự JSON, không tự thêm ký tự — nội dung thế nào thì lên chuỗi thế đó.

### 2. Kiểm tra xem trước giao dịch

Bên phải 「Xem trước giao dịch」liệt kê mọi thông tin quan trọng trước khi ký: ví gửi, địa chỉ nhận (chính ví hiện tại), số tiền kèm `0 BNB`, số dư ví, Gas dự kiến và Gas dùng, cùng Calldata cuối và hash nội dung.

<figure><img src="../../.gitbook/assets/en-tool-ins-preview.png" alt=""><figcaption><p>Kiểm tra calldata cuối và Gas dự kiến trước khi ký</p></figcaption></figure>

Nhấp `Sao chép` góc phải Calldata để lưu trữ; hash nội dung phải khớp dữ liệu bạn đối chiếu ở nơi khác.

### 3. Mở cài đặt nâng cao khi cần

Trong 「Cài đặt nâng cao」điền được `Gas Price (Gwei)` (trống là tự động), `Gas Limit` (trống là ước lượng), `Số lần thực thi` (mỗi ví 1–50 lần), độ trễ min/max (giây); chế độ hàng loạt còn chọn `Số ví song song` (1–5, mặc định 1 là tuần tự).

<figure><img src="../../.gitbook/assets/en-tool-ins-advanced.png" alt=""><figcaption><p>Cài đặt nâng cao: Gas, số lần, độ trễ và song song</p></figcaption></figure>

### 4. Kiểm tra và inscription

Nhấp `Kiểm tra và inscription`, cửa sổ 「Xác nhận giao dịch inscription」hiện: ví, chuỗi, địa chỉ nhận, số tiền kèm, kích thước dữ liệu và toàn bộ nội dung sẽ ghi. Kiểm tra đúng rồi nhấp `Ký và gửi`, xác nhận trong ví.

<figure><img src="../../.gitbook/assets/en-tool-ins-confirm.png" alt=""><figcaption><p>Cửa sổ xác nhận liệt kê ví, chuỗi, kích thước và nội dung đầy đủ</p></figcaption></figure>

## Kết quả và lưu ý

* Giao dịch xác nhận thì dữ liệu nằm trong calldata; 「Lịch sử thực thi cục bộ」ghi hash và trạng thái, có thể nhấp `Sao chép lịch sử` để xuất đối chiếu.
* Inscription thành công không đồng nghĩa Mint thành công. Ticker có lần đầu xuất hiện hay không, tổng cung và số dư người giữ đều do Indexer giao thức tính; trang không giả trạng thái này.
* Cùng một ví sẽ đọc pending nonce trước, rồi phát liên tục theo nonce + 1, phát hết mới chờ biên lai; nếu tab khác trong cùng trình duyệt đang inscription, trang sẽ chặn lần thực thi thứ hai.
* Nhiều ví hàng loạt ký lần lượt bằng ví trong két mã hóa cục bộ, khóa riêng không tải lên; chọn 「tiếp tục ví khác sau khi thất bại」để bỏ qua ví lỗi và chạy tiếp.
* Nội dung lên chuỗi rồi không sửa được; trước khi gửi đối chiếu Calldata và hash một lần.

## Câu hỏi thường gặp

### Q: Vì sao địa chỉ nhận là 「chính ví hiện tại」?

**A:** Loại inscription này không có hợp đồng mint, dữ liệu chính là nội dung giao dịch. Giao dịch gửi cho mình không kèm chuyển tiền, chỉ ghi calldata lên chuỗi.

### Q: Inscription có cần điền địa chỉ hợp đồng không?

**A:** Không. Công cụ tạo một giao dịch EVM thường, nên chỉ cần nội dung, ví và mạng.

### Q: Nhiều ví hàng loạt có phải bấm xác nhận từng ví không?

**A:** Không. Chế độ hàng loạt ký cục bộ bằng ví trong két, gửi lần lượt (hoặc theo số song song đã chọn); khóa riêng chỉ ở máy, không tải lên.

### Q: Một inscription tối đa bao nhiêu?

**A:** Tối đa 64 KB mỗi bản. Nội dung càng lớn calldata càng lớn, Gas càng cao; vượt giới hạn sẽ được nhắc ngay dưới ô nhập.
