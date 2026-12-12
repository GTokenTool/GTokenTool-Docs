---
description: "Thu gom hàng loạt trên Sui: gom tài sản từ nhiều ví về một địa chỉ."
---

# Hướng dẫn thu gom hàng loạt trên chuỗi Sui

Chế độ “Nhiều gửi một”của công cụ chia hàng loạt GTokenTool dùng để gom tài sản trong **nhiều ví** về **một địa chỉ đích**. Chỉ cần nhập private key của các ví nguồn và điền địa chỉ nhận là chạy hàng loạt được, phù hợp để thu hồi SUI hoặc token đang nằm rải rác ở nhiều ví.

Phí dịch vụ nền tảng là **0.1 SUI / ví nguồn**, Gas on-chain trả riêng. Mỗi ví nguồn cần tối thiểu 0.102 SUI (0.1 phí dịch vụ + 0.002 dự phòng Gas), ví thấp hơn mức này sẽ bị bỏ qua.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Private key của các ví cần thu gom (mỗi dòng một key).
3. Địa chỉ nhận (tài sản của mọi ví nguồn đều được gửi về đây).
4. Mỗi ví nguồn để lại một ít SUI trả Gas và phí dịch vụ.

## Các bước thao tác

### 1. Mở trang nhiều gửi một

Thu gom hàng loạt: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)

Kiểm tra ở góc phải trên xem mạng đang là “Mainnet”; cũng có thể chuyển từ chế độ khác sang qua khối “Module này”bên phải.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Kết nối ví ở góc phải trên"><figcaption><p>Kiểm tra Mainnet ở góc phải trên rồi nhấp “Kết nối ví”</p></figcaption></figure>

### 2. Chọn token và điền địa chỉ nhận

* **Token**: chọn SUI hoặc token cụ thể cần thu gom;
* **Địa chỉ nhận**: mọi token thu gom từ các ví đều được gửi về đây;
* **Số lượng mỗi ví**: để trống là lấy toàn bộ; với SUI gốc, phần Gas sẽ được trừ trước.

<figure><img src="../.gitbook/assets/en-sui3-sweep-settings.png" alt="Cài đặt thu gom"><figcaption><p>Cài đặt thu gom: token, địa chỉ nhận, số lượng mỗi ví</p></figcaption></figure>

### 3. Xác nhận phí dịch vụ

Phí dịch vụ thu theo từng ví nguồn (0.1 SUI / ví) và được trả cùng giao dịch thu gom của ví đó. Trang hiển thị tổng phí dự kiến; ví thiếu số dư, bị bỏ qua hoặc giao dịch thất bại thì không bị thu phí.

<figure><img src="../.gitbook/assets/en-sui3-sweep-fee.png" alt="Phí dịch vụ"><figcaption><p>Phí dịch vụ: 0.1 SUI / ví nguồn</p></figcaption></figure>

### 4. Nhập ví nguồn

Trong “Nhập ví nguồn”, mỗi dòng dán một private key hoặc tải tệp lên; hỗ trợ định dạng `suiprivkey…`, Base64 hoặc Hex. Private key chỉ dùng trong bộ nhớ máy bạn để ký, không tải lên, không ghi vào bộ nhớ trình duyệt.

<figure><img src="../.gitbook/assets/en-sui3-sweep-import.png" alt="Nhập ví nguồn"><figcaption><p>Nhập ví nguồn: private key chỉ ký tại máy</p></figcaption></figure>

### 5. Bắt đầu thu gom

Nhấp “Bắt đầu thu gom”, hệ thống ký và gửi theo từng lô ngay trên máy; trang hiển thị số ví nhận diện được và kết quả thực hiện.

## Kết quả và lưu ý

* Thu gom thành công, số dư địa chỉ nhận tăng lên và tra được giao dịch tương ứng trên Suiscan.
* Phí dịch vụ là **0.1 SUI / ví nguồn**; mỗi ví nguồn cần tối thiểu 0.102 SUI, thấp hơn sẽ bị bỏ qua.
* Với SUI gốc, hệ thống mô phỏng Gas thực tế và trừ chính xác, mục tiêu là quét sạch số dư ví nguồn về 0.
* Chỉ ví khởi tạo được giao dịch thu gom mới bị thu phí; ví thiếu số dư, bị bỏ qua hoặc thất bại không bị thu.
* Private key chỉ dùng tại máy, vẫn nên dùng ví tạm chuyên dụng, chạy thử số lượng nhỏ trước khi làm hàng loạt.

## Câu hỏi thường gặp

### Q: Thu gom xong ví nguồn có về 0 không?

**A:** Khi thu gom SUI gốc, hệ thống mô phỏng Gas và trừ chính xác, mục tiêu là quét số dư ví nguồn về 0.

### Q: Vì sao một số ví bị bỏ qua?

**A:** Ví nguồn có số dư dưới 0.102 SUI (phí dịch vụ + dự phòng Gas) sẽ bị bỏ qua; nạp thêm rồi thử lại là được.

### Q: Private key có bị tải lên không?

**A:** Không. Private key chỉ dùng trong bộ nhớ của trang này để ký tại máy, không tải lên, không ghi vào bộ nhớ trình duyệt.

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
