---
description: "Tạo hàng loạt địa chỉ ví và khóa riêng Solana ngay trên máy, xuất được Excel, không thu phí dịch vụ."
---

# Tạo địa chỉ ví Solana hàng loạt

Công cụ **tạo ví hàng loạt** của GTokenTool sinh nhiều địa chỉ và khóa riêng Solana ngay trên trình duyệt: nhập số lượng, bấm 「Tạo ví」, rồi có thể 「Xuất Excel」. Phù hợp cho ma trận địa chỉ tạm, phát airdrop và những việc tương tự.

Phí dịch vụ nền tảng: **không**. Toàn bộ quá trình tạo diễn ra cục bộ, nền tảng không lấy được seed phrase hay khóa riêng.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=7WbdDzfv_20" %}

## Chuẩn bị

1. Chỉ cần một máy tính hoặc trình duyệt trên điện thoại (công cụ này **không cần kết nối ví**).
2. Xuất và sao lưu ngay sau khi tạo; nên coi đây là ví tạm, không dùng để giữ tài sản chính.
3. Chọn mạng **Solana Mainnet**. Ảnh demo có thể hiện 「Connect」dù chưa kết nối thật — công cụ này vốn không yêu cầu kết nối ví.

## Các bước thao tác

### 1. Mở trang tạo ví hàng loạt

Mở trang: [https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

Ở góc phải trên, xác nhận đúng ngôn ngữ hiển thị và mạng **Solana Mainnet**. Trang sẽ báo: quá trình tạo ví diễn ra hoàn toàn trên máy của bạn.

<figure><img src="../../.gitbook/assets/01-batch-create-wallet-form.png" alt="Biểu mẫu tạo ví hàng loạt"><figcaption><p>Tạo hàng loạt địa chỉ ví SOL (nhập số lượng / tạo ví / xuất Excel)</p></figcaption></figure>

### 2. Nhập số lượng và tạo ví

Trong 「Nhập số lượng」điền số ví muốn tạo rồi bấm 「Tạo ví」. Trang sẽ liệt kê địa chỉ và khóa riêng (base58).

{% hint style="warning" %}
Kết quả có chứa khóa riêng. Đừng chụp màn hình rồi gửi đi, cũng đừng thao tác trên thiết bị không tin cậy. Tạo xong hãy xuất và sao lưu càng sớm càng tốt.
{% endhint %}

### 3. Xuất Excel và sao lưu

Bấm 「Xuất Excel」để lưu địa chỉ cùng khóa riêng về máy. Mở thử thấy tệp bình thường rồi hãy đóng trang.

{% hint style="info" %}
Khóa riêng và quá trình tạo đều diễn ra cục bộ trên trình duyệt, nền tảng không lưu khóa riêng của bạn. Ví tạo ra nên chỉ dùng tạm, xong việc có thể bỏ; nếu cần dùng lâu dài thì bắt buộc phải tự sao lưu cẩn thận.
{% endhint %}

## Kết quả và lưu ý

* Trang liệt kê địa chỉ và khóa riêng, mở được tệp Excel để đối chiếu tức là đã tạo xong.
* Phí dịch vụ: không; các thao tác on-chain sau này vẫn cần tự có SOL trả phí mạng.
* Tuyệt đối không dùng khóa riêng chưa sao lưu để giữ tài sản lớn.

## Câu hỏi thường gặp

### Q: Ví tạo ra có khóa riêng không? Xuất thế nào?

**A:** Có. Mỗi ví đều có khóa riêng tương ứng, tạo xong bấm 「Xuất Excel」để lưu lại.

### Q: Khóa riêng có bị tải lên nền tảng không?

**A:** Không. Việc tạo ví và xử lý khóa riêng đều diễn ra trên trình duyệt, nền tảng không tải lên hay lưu khóa riêng.

### Q: Có dùng để giữ tài sản chính được không?

**A:** Không nên. Hãy coi đây là ví tạm; nếu dùng lâu dài, nhất định phải sao lưu khóa riêng / seed phrase ngoại tuyến và kiểm tra bản sao lưu đầy đủ.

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
