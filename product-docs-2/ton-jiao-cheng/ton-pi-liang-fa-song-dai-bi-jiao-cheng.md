---
description: Các bước gửi hàng loạt trên TON
---

# Hướng dẫn gửi token TON hàng loạt

Dùng công cụ gửi hàng loạt để gửi TON gốc hoặc token Jetton cho nhiều địa chỉ trong một lần. Điền địa chỉ token, dán hoặc tải danh sách nhận, kiểm tra bản xem trước rồi ký theo từng lô trong ví. Mỗi lô tối đa 100 địa chỉ, phí dịch vụ nền tảng 0.02 TON/địa chỉ, Gas on-chain trả riêng.

## Video hướng dẫn

{% embed url="https://youtu.be/4CttLC6Gg10" %}

## Chuẩn bị

1. Ví Tonkeeper ([Hướng dẫn cài ví Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Gửi TON thì chuẩn bị số tiền chuyển và Gas; gửi Jetton thì dự phòng Gas theo hướng dẫn trên trang, phần chưa dùng hết sẽ tự hoàn lại.
3. Danh sách nhận: hai cột địa chỉ và số lượng, hỗ trợ dán trực tiếp, CSV, TXT, XLSX, cũng có thể nhấp 「Tải mẫu」.
4. Mỗi lô tối đa 100 địa chỉ, phí dịch vụ nền tảng 0.02 TON/địa chỉ.
5. Mặc định dùng mainnet TON; muốn testnet thì thêm `?testnet` vào sau địa chỉ.

## Các bước thao tác

### 1. Kết nối ví

Mở trang gửi hàng loạt [https://ton.gtokentool.com/send](https://ton.gtokentool.com/send), nhấp 「Kết nối ví」ở góc phải trên, chọn Tonkeeper và xác nhận kết nối.

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>Nhấp 「Kết nối ví」ở góc phải trên</p></figcaption></figure>

### 2. Chọn đối tượng gửi

* Gửi **TON gốc**: để trống địa chỉ token.
* Gửi **token khác (Jetton)**: điền địa chỉ hợp đồng chính của token, trang sẽ tự đọc tên, ký hiệu và độ chính xác.

<figure><img src="../.gitbook/assets/ton-send-object-2026-12.png" alt=""><figcaption><p>Để trống địa chỉ token là gửi TON gốc</p></figcaption></figure>

### 3. Điền địa chỉ nhận

Hỗ trợ ba cách, chọn một:

* **Dán trực tiếp:** mỗi dòng một địa chỉ, cũng hỗ trợ cách nhau bằng dấu phẩy hoặc dấu cách.
* **Tải danh sách:** hỗ trợ CSV / TXT / XLSX, hai cột 「địa chỉ, số lượng」, có thể nhấp 「Tải mẫu」.
* **Dán địa chỉ trước, bổ sung số lượng sau:** khi nhiều địa chỉ, có thể chỉ điền địa chỉ rồi dùng 「Số lượng đồng nhất」bên phải để điền bổ sung một lần.

Mỗi lô tối đa 100 địa chỉ, vượt quá sẽ tự chia lô.

### 4. Điền số lượng

Địa chỉ và số lượng phải tương ứng từng dòng, số lượng phải khớp:

* **Số lượng đồng nhất:** cả lô cùng một số, điền xong nhấp 「Áp dụng cho tất cả」.
* **Ngẫu nhiên trong khoảng:** điền giá trị nhỏ nhất và lớn nhất, sinh ngẫu nhiên số lượng cho từng địa chỉ.

Đầu hai cột hiển thị số dòng hợp lệ; địa chỉ sai định dạng, dòng chưa điền số lượng sẽ bị tô đỏ, sửa xong mới tiếp tục.

<figure><img src="../.gitbook/assets/ton-send-list-2026-12.png" alt=""><figcaption><p>Địa chỉ và số lượng tương ứng từng dòng, bên dưới xem trước kết quả ghép cặp</p></figcaption></figure>

### 5. Kiểm tra bản xem trước và gửi

「Xem trước ghép cặp」liệt kê từng dòng địa chỉ, số lượng và trạng thái. Trước khi ký hãy kiểm tra:

* số địa chỉ hợp lệ và tổng tiền có đúng không;
* phí dịch vụ có khớp số địa chỉ không (0.02 TON/địa chỉ).

Xác nhận xong nhấp 「Gửi」và xác nhận theo từng lô trong ví:

* Gửi TON: mỗi lô một lần xác nhận, gửi thẳng.
* Gửi Jetton: mỗi lô hai lần xác nhận, trước hết cấp quyền cho hợp đồng hàng loạt dùng hạn mức của lô này, rồi mới phát lệnh phân phối.

Hợp đồng hàng loạt sẽ dự phòng Gas, phần chưa dùng hết tự hoàn lại.

### 6. Về phí

* **Phí dịch vụ nền tảng:** 0.02 TON/địa chỉ.
* **Gas on-chain:** lấy theo số tiền hiển thị ở trang xác nhận của ví.
* **Ví dụ:** 100 địa chỉ = 2 TON phí dịch vụ (chưa gồm Gas), tự gộp thành một lô để gửi.

## Kết quả và lưu ý

* Mỗi lô sau khi xác nhận trong ví, trang sẽ hiển thị kết quả theo lô; có thể đối chiếu trên trình duyệt khối TON bằng mã giao dịch hoặc địa chỉ nhận.
* Danh sách quá 100 địa chỉ sẽ tự chia lô, mỗi lô xác nhận một lần; gửi Jetton thì mỗi lô cần hai lần xác nhận (cấp quyền và gửi).
* Phí dịch vụ tính theo số địa chỉ thực tế, mỗi địa chỉ 0.02 TON; Gas dự phòng của hợp đồng hàng loạt chưa dùng hết sẽ tự hoàn lại.
* Địa chỉ và số lượng phải tương ứng từng dòng, dòng lệch số lượng hoặc sai định dạng sẽ bị tô đỏ, đừng bỏ qua mà gửi luôn.

## Câu hỏi thường gặp

### Q: Gửi hàng loạt TON và Jetton có cùng quy trình không?

**A:** Danh sách và xem trước giống nhau, nhưng Jetton phải cấp quyền cho hợp đồng hàng loạt dùng hạn mức của lô trước rồi mới phân phối, nên mỗi lô có hai lần xác nhận; TON gửi thẳng, chỉ một lần xác nhận.

### Q: Danh sách quá 100 địa chỉ thì sao?

**A:** Công cụ tự chia thành các lô 100 địa chỉ và yêu cầu ký theo từng lô. Phí dịch vụ tính theo số địa chỉ thực tế, mỗi địa chỉ 0.02 TON.

### Q: Vì sao phí hiển thị trong ví cao hơn phí dịch vụ?

**A:** Số tiền ví xác nhận còn gồm Gas on-chain và số dư dự phòng mà hợp đồng hàng loạt cần. Phí dịch vụ nền tảng chỉ là một phần, phần Gas chưa dùng hết thường được tự hoàn lại.

### Q: Vì sao gửi Jetton phải xác nhận hai lần?

**A:** Lần đầu là cấp quyền cho hợp đồng hàng loạt dùng hạn mức token của lô này, lần thứ hai mới chia token theo danh sách đến từng địa chỉ. Xác nhận cả hai lần mới hoàn tất việc gửi.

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
