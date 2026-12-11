---
description: "Đồng bộ bán token trong pool PancakeSwap V2 qua nhiều địa chỉ, mỗi ví đặt số lượng riêng, đóng gói một lần vào cùng khối."
---

# Hướng dẫn bán PancakeSwap V2 một cú nhấp

**Bán một cú nhấp của GTokenTool** hỗ trợ bể thanh khoản PancakeSwap V2: nhập nhiều ví, mỗi ví điền số lượng bán riêng, approve, bán và phí dịch vụ gửi cùng nhau, cố gắng rơi vào cùng khối.

Phù hợp token đã tốt nghiệp sang PancakeSwap V2 hoặc vốn giao dịch trong pool V2. Token còn sàn nội bộ FOUR.MEME dùng [Hướng dẫn bán FOUR](four-sell.md); pool thanh khoản tập trung PancakeSwap V3 dùng [Hướng dẫn bán PancakeSwap V3](pancakeswap-v3-sell.md).

## Chuẩn bị

1. Một máy tính hoặc điện thoại.
2. Ví BSC ([Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Địa chỉ token cần bán và coin bể gốc tương ứng trên PancakeSwap V2 (thường WBNB hoặc USDT).
4. Khóa riêng các ví giữ token, mỗi ví để dư BNB Gas.

## Các bước thao tác

### 1. Mở trang và xác nhận mạng

Vào `https://www.gtokentool.com/FourSell?chainId=56`, xác nhận mạng ở góc phải trên là **BNB Chain**.

Trang không cần kết nối ví: ví thêm bằng nhập khóa riêng hoặc tạo trực tiếp.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Trang bán một cú nhấp: góc phải trên xác nhận BNB Chain</p></figcaption></figure>

### 2. Điền địa chỉ token và chọn SWAP(V2)

Điền địa chỉ hợp đồng token, xác nhận tên, ký hiệu và độ chính xác hiển thị bên dưới, rồi trong 「Chọn DEX」nhấp **SWAP(V2)**.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-01.png" alt=""><figcaption><p>Chọn SWAP(V2), điền địa chỉ token và coin bể gốc</p></figcaption></figure>

### 3. Chọn coin bể gốc

「Chọn coin bể gốc」mặc định WBNB, cũng có thể chọn coin thường dùng trong danh sách hoặc dán địa chỉ hợp đồng coin bể gốc.

Chọn sai coin bể gốc sẽ không đọc được pool: trang báo 「không đọc được báo giá」. Khi đó xác nhận token ghép pool với coin nào trên PancakeSwap V2 (WBNB, USDT, BUSD…), đổi sang coin đúng là được. Thấy 「Đã tìm thấy pool của token này trên SWAP(V2)」thì route dùng được.

### 4. Đặt trượt giá

「Cài đặt trượt giá」mặc định 10%, chiết khấu theo báo giá số lượng bán thực tế từng ví làm mức khớp tối thiểu. Trượt giá quá nhỏ dễ thất bại, quá lớn có thể nhận giá kém.

### 5. Nhập hoặc tạo ví

Nhấp 「Tạo ví」hoặc 「Nhập ví」để mở quản lý ví:

* **Tạo ví**: điền số lượng rồi nhấp 「Tạo」, ví được mã hóa lưu trong trình duyệt máy; tạo xong xuất khóa riêng sao lưu ngay.
* **Nhập ví**: mỗi dòng một khóa riêng.

Mỗi ví giữ ít nhất 0.001 BNB làm Gas.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-02.png" alt=""><figcaption><p>Quản lý ví: nhập khóa riêng hoặc tạo ví mới</p></figcaption></figure>

### 6. Điền số lượng bán từng dòng

Ở cột 「Số lượng bán (ký hiệu)」điền cho từng ví:

* Số lượng giống nhau: điền một số vào 「Số lượng bán đồng nhất」, nhấp 「Áp dụng cho tất cả」;
* Muốn bán hết: nhấp 「Tối đa」dòng đó;
* Mỗi dòng đều phải điền, để trống sẽ được nhắc đích danh.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-03.png" alt=""><figcaption><p>Ba ví điền số lượng bán riêng, phí dịch vụ tổng theo bậc</p></figcaption></figure>

### 7. Nhấp 「Bán một cú nhấp」

Sau khi nhấp, trang lần lượt **lấy báo giá → lấy nonce → mô phỏng cả bó → ký cục bộ → gửi bundle → chờ đóng gói**. Lệnh nào mô phỏng không qua sẽ dừng trước khi ký, không mất tiền.

Thành công thì 「Trạng thái」hiển thị **Đã lên chuỗi**, bên dưới liệt kê approve, bán từng ví và phí dịch vụ ví thứ 1 trả; mã có thể nhấp 「Trình duyệt khối」để xem.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-04.png" alt=""><figcaption><p>Bán thành công: approve, bán và phí dịch vụ đã lên chuỗi cùng bó</p></figcaption></figure>

## Kết quả và lưu ý

* Nhiều địa chỉ bán cùng khối, giảm tác động giá của một lệnh lớn; không bảo đảm bán giá cao nhất.
* Phí dịch vụ 0.008 BNB/địa chỉ (≤10), trên 10 tính 0.005 BNB/địa chỉ, ví thứ 1 trả chung; mỗi ví để thêm khoảng 0.001 BNB Gas.
* Coin bể gốc phải trùng với pool V2 của token, nếu không sẽ không đọc được báo giá; V2 là pool chuẩn mức phí cố định.
* Mô phỏng không qua thì không lên chuỗi, không trừ phí dịch vụ; sửa số dư, approve hoặc báo giá trước.
* Khóa riêng chỉ ký cục bộ; dùng ví mới chuyên dụng, bán xong thay ngay.

## Câu hỏi thường gặp

### Q: Chọn V2 hay V3?

**A:** Xem thanh khoản token ở pool nào. PancakeSwap V2 là pool chuẩn mức phí cố định, V3 là pool thanh khoản tập trung chia theo mức phí; chọn nhầm DEX trong trang sẽ không đọc được báo giá.

### Q: Điền coin bể gốc là gì?

**A:** Là coin còn lại trong cặp pool V2 của token. Phổ biến nhất là WBNB, cũng có USDT, BUSD…; không chắc thì vào trang token trên PancakeSwap xem cặp giao dịch.

### Q: Vì sao có giao dịch approve?

**A:** Khi ví chưa approve token cho route V2, hệ thống tự approve trước rồi bán; approve và bán đều hiện trong danh sách kết quả.

### Q: Phí dịch vụ tính thế nào?

**A:** Từ 10 địa chỉ trở xuống 0.008 BNB/địa chỉ, trên 10 địa chỉ tính 0.005 BNB/địa chỉ, ví thứ 1 trả chung; mỗi ví để thêm khoảng 0.001 BNB Gas.

### Q: Khóa riêng có an toàn không?

**A:** Khóa riêng chỉ ký cục bộ, không tải lên máy chủ. Nên dùng ví mới chuyên dụng, bán xong thay ngay.
