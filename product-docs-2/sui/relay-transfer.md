---
description: "Chuyển qua trung gian trên Sui: trung chuyển qua nhiều lớp ví mới, che đường đi của dòng tiền on-chain."
---

# Hướng dẫn chuyển qua trung gian trên chuỗi Sui

Chế độ 「Chuyển qua trung gian」của công cụ chia hàng loạt GTokenTool dùng **nhiều lớp ví mới trung chuyển** để đưa SUI từ ví nguồn qua từng lớp đến địa chỉ nhận cuối, tránh việc địa chỉ cuối bị liên kết trực tiếp với ví nguồn. Trung chuyển chỉ hỗ trợ SUI, số lần có thể đặt từ 1 đến 500 chặng.

Phí dịch vụ tính theo số địa chỉ trung gian và số chặng (ví dụ trên trang: khoảng 10 SUI cho mỗi 100 địa chỉ trung gian), mỗi chặng còn phải dự phòng Gas on-chain; số tiền nhận được sẽ thấp hơn số đã nhập, lấy theo ước tính trên trang.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài ví Sui Wallet (hiện có tên Slush): [Hướng dẫn cài và dùng ví Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Ví nguồn (đã kết nối) hoặc private key của ví nguồn.
3. Đủ SUI: số tiền + phí dịch vụ + Gas mỗi chặng.
4. Địa chỉ nhận cuối cùng.

## Các bước thao tác

### 1. Mở trang chuyển qua trung gian

Chuyển qua trung gian: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay)

Kiểm tra ở góc phải trên xem mạng đang là 「Mainnet」; cũng có thể chuyển sang từ khối 「Module này」bên phải. Trang đi theo ba bước 「Tạo → Kiểm tra lại → Trung chuyển」.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Kết nối ví ở góc phải trên"><figcaption><p>Kiểm tra Mainnet ở góc phải trên rồi nhấp 「Kết nối ví」</p></figcaption></figure>

### 2. Chọn nguồn và token

* **Nguồn**: chọn 「Ví」(ví đang kết nối) hoặc 「Private key」;
* **Token**: trung chuyển chỉ hỗ trợ SUI.

### 3. Điền số tiền và số lần trung chuyển

* **Số tiền**: lượng SUI đưa vào ví trung gian đầu tiên;
* **Số lần trung chuyển**: chọn 10 / 50 / 100 / 200 / 500, hoặc tự đặt (1–500). Càng nhiều lần thì càng mất thời gian và Gas.

### 4. Điền địa chỉ nhận cuối và xem ước tính

Nhập địa chỉ nhận cuối (địa chỉ nhận phần SUI còn lại), trang sẽ hiển thị ước tính:

<figure><img src="../.gitbook/assets/en-sui3-relay-settings.png" alt="Cài đặt trung chuyển và ước tính"><figcaption><p>Cài đặt trung chuyển: nguồn, số tiền, số lần, địa chỉ nhận và ước tính</p></figcaption></figure>

* **Phí dịch vụ**: tính theo số địa chỉ trung gian và số chặng;
* **Gas trừ đi**: theo Gas thực tế on-chain;
* **Số tiền nhận tối đa**: số tiền còn lại sau khi trừ Gas thực tế của mỗi lần trung chuyển.

### 5. Tạo địa chỉ trung gian và trung chuyển từng lớp

Nhấp 「Tạo địa chỉ trung gian」, trình duyệt sẽ tạo các ví trung gian nhiều lớp ngay trên máy. Trước khi bắt đầu chuyển, hãy xuất và lưu giữ private key của các ví trung gian; sau đó ký từng lớp theo hướng dẫn trên trang để hoàn tất.

## Kết quả và lưu ý

* Mỗi chặng đều trừ Gas thực tế nên số tiền nhận cuối thấp hơn số đã nhập; càng nhiều lần, Gas càng cao.
* Ví trung gian được tạo ngay trên máy, nhất định phải xuất và lưu private key trước khi bắt đầu, nếu không sẽ không lấy lại được.
* Phí dịch vụ tính theo số địa chỉ trung gian và số chặng (ví dụ trên trang: khoảng 10 SUI cho mỗi 100 địa chỉ trung gian), lấy theo ước tính trên trang.
* Chỉ hỗ trợ SUI; ví nguồn thiếu số dư có thể thất bại giữa chừng.

## Câu hỏi thường gặp

### Q: Trung chuyển tính phí thế nào?

**A:** Tính theo số địa chỉ trung gian và số chặng (khoảng 10 SUI cho mỗi 100 địa chỉ trung gian), mỗi chặng còn phải dự phòng Gas on-chain; số tiền nhận cuối sẽ thấp hơn số đã nhập.

### Q: Có cần lưu private key của ví trung gian không?

**A:** Có. Ví trung gian được tạo ngay trên trình duyệt, hãy xuất và lưu giữ cẩn thận trước khi bắt đầu.

### Q: Số lần trung chuyển có đổi được không?

**A:** Được, hỗ trợ 1–500 chặng; càng nhiều lần thì thời gian và Gas càng cao.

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
