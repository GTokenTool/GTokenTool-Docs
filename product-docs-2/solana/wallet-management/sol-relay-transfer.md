---
description: "Gửi SOL qua nhiều chặng bằng các địa chỉ chuyển tiếp tạo cục bộ; phí 0.0001 SOL/địa chỉ chuyển tiếp."
---

# Chuyển tiếp SOL

Công cụ **chuyển tiếp** của GTokenTool (nằm trong mục **Công cụ hàng loạt** trên thanh bên) dùng nhiều địa chỉ chuyển tiếp tạo cục bộ để đưa SOL từ ví thanh toán qua vài chặng rồi tới địa chỉ nhận cuối cùng. Phù hợp khi cần giảm liên hệ trực tiếp giữa ví gửi và ví nhận.

Phí dịch vụ là **0.0001 SOL / địa chỉ chuyển tiếp**. Ngoài ra mỗi chặng có phí mạng cơ bản khoảng **0.000005 SOL**, cùng tiền tip Jito tùy chọn (mặc định 0.0001, có thể chọn nhanh 0.0003, siêu nhanh 0.0008 hoặc tự đặt). Số nhận về xấp xỉ bằng: số tiền nhập − phí dịch vụ × số chặng − phí cơ bản mỗi chặng − tip Jito mỗi chặng.

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), hoặc khóa riêng của ví thanh toán.
2. Địa chỉ nhận cuối cùng (kiểm tra nhiều lần; đừng copy từ lịch sử “giao dịch gần đây”không rõ nguồn).
3. Ví thanh toán đủ SOL: vốn chuyển, phí dịch vụ, phí mạng và tip Jito.
4. Chọn mạng **Solana Mainnet**. Ảnh demo có thể chưa kết nối thật; khi thao tác hãy chọn mainnet.

## Các bước thao tác

### 1. Mở chuyển tiếp và chọn nguồn thanh toán

Mở trang: [https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)

Ví thanh toán có thể chọn “Ví”hoặc “Khóa riêng”. Kết nối hoặc nhập xong có thể bấm “Làm mới”.

<figure><img src="../../.gitbook/assets/en-solwal-relay-source.png" alt="Nguồn thanh toán"><figcaption><p>Nguồn thanh toán: ví hoặc khóa riêng; bên phải là đường chuyển</p></figcaption></figure>

### 2. Điền số lượng, số lần chuyển và địa chỉ nhận cuối

* **Số lượng chuyển**: ví dụ mặc định 0.1 SOL.
* **Ví nhận cuối**: điền địa chỉ đích.
* **Số lần chuyển**: chọn nhanh 10 / 50 / 100 / 200 / 500, hoặc tự đặt (chính là số địa chỉ chuyển tiếp).

Bên dưới hiển thị GAS hao hụt dự kiến, phí dịch vụ dự kiến và số tiền nhận dự kiến. Hãy chắc chắn số nhận đủ lớn (quá nhỏ có thể thất bại).

<figure><img src="../../.gitbook/assets/en-solwal-relay-params.png" alt="Tham số chuyển"><figcaption><p>Số lượng chuyển, ví nhận cuối và số lần chuyển</p></figcaption></figure>

### 3. Đặt tip Jito và hoàn tác giao dịch (tùy chọn)

Tip có thể chọn mặc định 0.0001, nhanh 0.0003, siêu nhanh 0.0008 hoặc tự đặt. “Hoàn tác giao dịch”mặc định tắt; bật lên thì giao dịch thất bại không mất Gas nhưng phải trả tip bundle Jito cao hơn (trang ghi thực tế khoảng 0.0008 SOL trở lên), thường nên để tắt.

<figure><img src="../../.gitbook/assets/en-solwal-relay-tip.png" alt="Cài đặt nâng cao"><figcaption><p>Hoàn tác giao dịch và tip</p></figcaption></figure>

### 4. Tạo ví chuyển tiếp và nhớ lưu seed phrase

Bấm “Tạo ví chuyển tiếp”. Công cụ dựng đường chuyển **ngay trên máy**.

{% hint style="danger" %}
Tạo xong hãy tải về hoặc lưu ngoại tuyến seed phrase của ví chuyển tiếp ngay. Seed phrase tương đương khóa riêng. Chưa lưu mà đã tiếp tục chuyển, nếu bị ngắt giữa chừng thì tiền có thể kẹt ở địa chỉ chuyển tiếp và rất khó lấy lại. Cũng có thể dùng “Đã có seed phrase? Khôi phục tác vụ”để tiếp tục sau khi bị ngắt.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solwal-relay-generate.png" alt="Tạo ví chuyển tiếp"><figcaption><p>Tạo ví chuyển tiếp; cũng có thể dùng “Khôi phục tác vụ”để tiếp tục lệnh bị ngắt</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-relay-restore-modal.png" alt="Khôi phục tác vụ bị ngắt"><figcaption><p>Khôi phục tác vụ bị ngắt: dán 12/24 từ</p></figcaption></figure>

### 5. Kiểm tra đường đi và bắt đầu chuyển

Đường đi hiển thị: điểm đầu → N địa chỉ chuyển tiếp → điểm cuối. Xác nhận lần nữa seed phrase đã lưu, địa chỉ nhận đúng rồi bắt đầu chuyển và ký trong ví. Dòng phí: **0.0001 SOL / địa chỉ**.

<figure><img src="../../.gitbook/assets/en-solwal-relay-path.png" alt="Đường chuyển và phí dự kiến"><figcaption><p>Đường chuyển và phí dự kiến</p></figcaption></figure>

{% hint style="info" %}
Công cụ chạy cục bộ. Hãy lưu seed phrase của ví chuyển tiếp ngoại tuyến; nền tảng không giữ hộ.
{% endhint %}

## Kết quả và lưu ý

* Địa chỉ đích nhận được lượng SOL quanh mức dự kiến và theo dõi được đường đi trên [Solscan](https://solscan.io) tức là đã xong.
* Phí mạng thực tế có thể dao động chút ít.
* Mất seed phrase ví chuyển tiếp mà tác vụ bị ngắt thì có thể không tiếp tục hay lấy lại được tiền đang kẹt.

## Câu hỏi thường gặp

### Q: Khác gì chuyển thường?

**A:** Chuyển thường đi thẳng A → B; chuyển tiếp đi qua nhiều địa chỉ chuyển tiếp tạo cục bộ rồi mới tới đích.

### Q: Có phải nạp SOL trước cho từng địa chỉ chuyển tiếp không?

**A:** Không cần. Công cụ tự thực hiện theo đường đi; chỉ cần ví thanh toán đủ số dư cho toàn bộ phí và vốn.

### Q: Giữa chừng thất bại thì sao?

**A:** Nếu đã lưu seed phrase, dùng “Đã có seed phrase? Khôi phục tác vụ”để tiếp tục. Chưa lưu thì rủi ro rất cao.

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
