---
description: "Tạo token trên bất kỳ chuỗi EVM nào: bytecode do ví trực tiếp triển khai, phù hợp chuỗi mới và chuỗi ít phổ biến chưa được trang chính kết nối"
---

# Tạo token trên chuỗi bất kỳ

Trang tạo của trang chính chỉ kết nối các mạng thường dùng. Nếu chuỗi đích không có trong danh sách, dùng [token.gtokentool.com](https://token.gtokentool.com/): không qua hợp đồng nền tảng, bytecode giao trực tiếp cho ví của bạn triển khai; dùng được với mọi chuỗi EVM mà ví chuyển được.

## Khác gì với trang tạo của trang chính

| | Tạo token chuỗi bất kỳ | Trang tạo trang chính |
| --- | --- | --- |
| Mạng hỗ trợ | Mọi chuỗi EVM ví chuyển được | Chuỗi phổ biến đã kết nối |
| Chế độ token | Token chuẩn, token thuần phí | 7 loại token |
| Cách triển khai | Bytecode do ví trực tiếp triển khai | Triển khai qua trang nền tảng |
| Phù hợp | Chuỗi mới, chuỗi ít phổ biến, testnet | Dự án thông thường trên chuỗi phổ biến |

## Chuẩn bị

1. Một ví EVM, đã thêm RPC và chainId của mạng đích trong ví.
2. Coin gốc của mạng đích để trả phí triển khai và Gas on-chain. FEE ở đầu trang hiển thị phí triển khai lần này; kết nối ví là thấy.
3. Thông tin token: tên, ký hiệu, độ chính xác (mặc định 18), tổng cung và địa chỉ quản trị.

## Các bước thao tác

### 1. Mở trang và kết nối ví

Mở [token.gtokentool.com](https://token.gtokentool.com/), nhấp “Kết nối ví”ở góc phải trên, chuyển ví sang mạng muốn triển khai. “Mạng hiện tại”ở đầu trang hiển thị mạng của ví.
<figure><img src="../.gitbook/assets/en-any-connect-2026-12.png" alt=""><figcaption><p>Kết nối ví xong, đầu trang hiển thị địa chỉ; FEE và mạng hiện tại nằm trên khu vực tạo</p></figcaption></figure>


### 2. Chọn chế độ token

- **Token chuẩn**: chỉ có tên, ký hiệu, độ chính xác, tổng cung và chủ sở hữu, hợp đồng sạch.
- **Token thuần phí**: thêm thuế marketing, thuế đốt và ví marketing trên nền token chuẩn.
<figure><img src="../.gitbook/assets/en-any-mode-2026-12.png" alt=""><figcaption><p>Chọn “Token thuần phí”sẽ hiện thêm thuế marketing, thuế đốt và ví marketing</p></figcaption></figure>


### 3. Điền thông tin token

Lần lượt điền tên, ký hiệu, độ chính xác, tổng cung và địa chỉ quản trị. Nếu chọn token thuần phí thì điền thêm thuế marketing, thuế đốt và ví marketing nhận thuế.

“Tham số công khai”mặc định thu gọn; cần thiết lập kèm thì mở ra điền.
<figure><img src="../.gitbook/assets/en-any-form-2026-12.png" alt=""><figcaption><p>Điền tên, ký hiệu, độ chính xác, tổng cung và địa chỉ quản trị</p></figcaption></figure>


### 4. Kiểm tra phí và triển khai

Trang hiển thị phí triển khai lần này ở khu vực FEE; Gas on-chain trả riêng. Xác nhận thông tin rồi nhấp “Tạo token”, kiểm tra mạng và số tiền trong hộp thoại ví, sau đó xác nhận giao dịch.
<figure><img src="../.gitbook/assets/en-any-tools-2026-12.png" alt=""><figcaption><p>Sau triển khai có thể từ bỏ quyền sở hữu hợp đồng trong “Công cụ token”</p></figcaption></figure>


## Sau khi triển khai

1. Sao chép địa chỉ hợp đồng, xác nhận tên và tổng cung trên trình duyệt khối của mạng đích.
2. Trong ví chọn “Nhập token”thủ công, dán địa chỉ hợp đồng mới thấy số dư.
3. Muốn công cụ giá hiển thị biểu tượng, gửi thông tin theo [Cách gắn logo token](../dai-bi-zen-me-shang-tou-xiang-logo.md).
4. “Công cụ token”ở cuối trang nhập địa chỉ token để từ bỏ quyền sở hữu hợp đồng.
5. Cần giao dịch thì tạo thanh khoản trước, xem [Thanh khoản và tạo pool](../evm/liquidity/README.md).

## Kết quả và lưu ý

* Trang trả về giao dịch, tra được địa chỉ hợp đồng trên trình duyệt khối của mạng đích là triển khai thành công.
* FEE là phí triển khai nền tảng; Gas on-chain do mạng thu riêng; FEE từng chuỗi lấy theo hiển thị trên trang.
* Tên, ký hiệu, độ chính xác, tổng cung ghi vào hợp đồng rồi không sửa được.
* Từ bỏ quyền sở hữu không thể hoàn tác; xác nhận không còn muốn sửa nữa rồi hãy thao tác.
* Phát hành chỉ là bước đầu; trước khi giao dịch còn phải tự tạo pool, thêm thanh khoản.

## Câu hỏi thường gặp

### Q: Dùng được những chuỗi nào?

Mọi mạng EVM mà ví thêm và chuyển được, gồm chuỗi mới và chuỗi ít phổ biến chưa được trang chính kết nối. Chuỗi phi EVM (Solana, TON, Sui, Tron) không ở trang này; dùng trang riêng của từng chuỗi.

### Q: Khác gì trang tạo của trang chính?

Trang chính tổ chức theo mạng đã kết nối và 7 loại token, triển khai qua trang nền tảng; trang chuỗi bất kỳ chỉ có token chuẩn và token thuần phí, bytecode do ví trực tiếp triển khai, phù hợp chuỗi mới hơn.

### Q: Phí bao nhiêu?

Khu vực FEE hiển thị phí triển khai lần này, lấy theo hiển thị sau khi kết nối ví; Gas on-chain do mạng thu, tính riêng.

### Q: Triển khai xong có sửa tên hoặc tổng cung không?

Không. Tên, ký hiệu, độ chính xác và tổng cung ghi vào hợp đồng rồi không sửa được; xác nhận kỹ trước khi gửi.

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
