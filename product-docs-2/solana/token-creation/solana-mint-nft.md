---
description: "Từng bước theo đúng thứ tự giao diện để tạo NFT trên Solana: kết nối ví, tải ảnh, điền thông tin, thiết lập quyền và xác nhận."
hidden: true
---

# Cách tạo NFT trên Solana

Bài này đi theo đúng thứ tự của trang tạo, giải thích từng bước cách dùng GTokenTool tạo một NFT trên Solana: kết nối ví, chọn chế độ NFT, tải ảnh lên, điền thông tin, thiết lập quyền và cuối cùng xác nhận tạo. Mỗi bước đều kèm ảnh chụp giao diện, phù hợp cho người lần đầu thao tác đối chiếu theo.

Đây là cùng một tính năng với [Tạo NFT Solana](mint-nft.md); bài đó có kèm video minh họa.

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Phí dịch vụ nền tảng là 0.05 SOL. Cộng thêm tiền thuê tài khoản, phí mạng và các khoản linh tinh, ví thực tế cần chuẩn bị nhiều hơn 0.05 SOL; con số cụ thể lấy theo hiển thị trước khi gửi trên trang.
3. Chuẩn bị phần mềm vượt tường lửa (VPN/accelerator) để mạng ổn định.
4. Ảnh NFT (tải lên làm Logo) và thông tin liên quan.
5. Thao tác trên điện thoại thì dùng ví Phantom hoặc ví Web3 của OKX, đừng dùng ví TP: ví TP không tải Logo lên được.

## Các bước thao tác

### 1. Kết nối ví Phantom

Mở trang tạo token: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken), nhấp "Kết nối ví" và chọn nút mạng **Main** (mainnet). Ảnh dưới minh họa bằng testnet; tạo thật thì chọn Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-36-13.png" alt=""><figcaption><p>Nhấp kết nối ví và chọn mạng</p></figcaption></figure>

Nhấp "Kết nối ví" xong sẽ bật cửa sổ chọn ví, chọn ví Phantom và xác nhận kết nối trong ví. Trong ví cần có đủ SOL để trả phí dịch vụ 0.05 SOL cùng tiền thuê tài khoản, phí mạng và các khoản linh tinh; số tiền cụ thể lấy theo hiển thị trước khi gửi trên trang.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-11.png" alt=""><figcaption><p>Chọn ví Phantom</p></figcaption></figure>

Kết nối thành công, góc phải trên trang sẽ hiện địa chỉ ví của bạn.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>Địa chỉ ví hiển thị ở góc phải trên</p></figcaption></figure>

### 2. Chọn chế độ NFT

Nhấp vào ô chọn "Chế độ token" và chọn "NFT". Trang sẽ chuyển sang các ô dành cho NFT.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>Chọn chế độ NFT</p></figcaption></figure>

### 3. Tải ảnh NFT lên

Nhấp vào khu vực Logo và chọn ảnh muốn dùng làm NFT. Trang khuyến nghị kích thước 1000×1000 pixel, nhận định dạng png, jpg, gif. Nếu ảnh không tải lên được, hãy đổi mạng rồi thử lại. Tải lên thành công, ảnh và tên file sẽ hiển thị trong khu vực tải lên.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>Tải ảnh NFT lên</p></figcaption></figure>

### 4. Điền thông tin NFT

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>Điền thông tin NFT</p></figcaption></figure>

**Tên NFT**: tên của NFT, tối đa 32 ký tự.

**Ký hiệu NFT**: tên viết tắt của NFT, tối đa 10 ký tự.

**Mô tả NFT**: phần giới thiệu về NFT này.

### 5. Điền các mục không bắt buộc

Các mục dưới đây đều không bắt buộc, không cần thì để trống:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>Điền các mục không bắt buộc</p></figcaption></figure>

**Website**: link trang chủ của dự án.

**Telegram**: link Telegram.

**Twitter**: link Twitter (X).

**Discord**: link Discord.

**Thẻ (tag)**: thêm tối đa 5 thẻ. Nhập nội dung thẻ rồi nhấp nút "Thêm" là thêm được, thẻ không phù hợp có thể xóa.

### 6. Thiết lập tùy chọn nâng cao (không bắt buộc)

Bật công tắc "Tùy chọn nâng cao", bạn quyết định có từ bỏ các quyền sau ngay khi tạo hay không:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>Tùy chọn nâng cao</p></figcaption></figure>

**Từ bỏ quyền cập nhật**: từ bỏ rồi thì không sửa được metadata của NFT nữa (tên, ký hiệu, ảnh...).

**Từ bỏ quyền đóng băng**: từ bỏ rồi thì không đóng băng được token trong ví người nắm giữ nữa.

### 7. Nhấp "Xác nhận" để hoàn tất

Kiểm tra lại toàn bộ thông tin rồi nhấp nút "Xác nhận", sau đó xác nhận thanh toán trong cửa sổ ví bật lên. Tạo thành công, trang sẽ bật cửa sổ "Tạo token thành công" hiển thị địa chỉ hợp đồng token, có thể nhấp để sao chép.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>Tạo thành công, hiển thị địa chỉ hợp đồng</p></figcaption></figure>

## Kết quả và lưu ý

* Cửa sổ hiện "Tạo token thành công" kèm địa chỉ hợp đồng là NFT đã được tạo. Có thể tìm địa chỉ này trên trình duyệt khối Solana [https://solscan.io](https://solscan.io) để xem.
* Đã từ bỏ quyền là không khôi phục được, hãy cân nhắc kỹ trước khi tạo.
* Ví tạm thời chưa hiện ảnh hoặc tên là chuyện thường gặp do ví cập nhật thông tin chậm, có thể xem trên trình duyệt khối trước.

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
