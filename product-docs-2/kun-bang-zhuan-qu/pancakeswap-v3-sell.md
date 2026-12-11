---
description: "Đồng bộ bán token trong pool thanh khoản tập trung PancakeSwap V3 qua nhiều địa chỉ, mỗi ví đặt số lượng riêng, đóng gói một lần vào cùng khối."
---

# Hướng dẫn bán PancakeSwap V3 một cú nhấp

**Bán một cú nhấp của GTokenTool** hỗ trợ pool thanh khoản tập trung PancakeSwap V3: nhập nhiều ví, mỗi ví điền số lượng bán riêng, approve, bán và phí dịch vụ gửi cùng nhau, cố gắng rơi vào cùng khối.

Khác V2 ở chỗ **cùng một cặp token có nhiều mức phí** (0.01%, 0.05%, 0.25%, 1%); khi bán phải chọn Fee Tier trùng pool thực tế, nếu không sẽ không đọc được báo giá. Token còn sàn nội bộ FOUR.MEME dùng [Hướng dẫn bán FOUR](four-sell.md); pool V2 chuẩn dùng [Hướng dẫn bán PancakeSwap V2](pancakeswap-v2-sell.md).

## Chuẩn bị

1. Một máy tính hoặc điện thoại.
2. Ví BSC ([Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Địa chỉ token cần bán, coin bể gốc tương ứng và mức phí của pool V3 chứa token.
4. Khóa riêng các ví giữ token, mỗi ví để dư BNB Gas.

## Các bước thao tác

### 1. Mở trang và xác nhận mạng

Vào `https://www.gtokentool.com/FourSell?chainId=56`, xác nhận mạng ở góc phải trên là **BNB Chain**. Trang không cần kết nối ví.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Trang bán một cú nhấp: góc phải trên xác nhận BNB Chain</p></figcaption></figure>

### 2. Điền địa chỉ token, chọn SWAP(V3)

Điền địa chỉ hợp đồng token, xác nhận tên, ký hiệu và độ chính xác; trong 「Chọn DEX」nhấp **SWAP(V3)**.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-01.png" alt=""><figcaption><p>Chọn SWAP(V3), chọn coin bể gốc và Fee Tier</p></figcaption></figure>

### 3. Chọn coin bể gốc

「Chọn coin bể gốc」mặc định WBNB, cũng có thể chọn coin thường dùng trong danh sách hoặc dán địa chỉ coin bể gốc.

Coin bể gốc phải trùng pool V3 thực tế của token; chọn sai trang sẽ báo không đọc được báo giá.

### 4. Chọn Fee Tier

Trong 「Fee Tier」chọn mức phí của pool: **0.01% / 0.05% / 0.25% / 1%**.

Cùng một cặp token có thể có pool ở nhiều mức phí, nhưng thanh khoản thường tập trung ở một mức. Chọn sai mức sẽ không đọc được báo giá; thấy 「Đã tìm thấy pool của token này trên SWAP(V3)」thì route dùng được.

Không chắc mức phí thì vào trang token trên PancakeSwap xem mức phí của pool.

### 5. Đặt trượt giá

「Cài đặt trượt giá」mặc định 10%, chiết khấu báo giá số lượng bán thực tế từng ví làm mức khớp tối thiểu. Pool thanh khoản tập trung V3 biến động giá có thể nhanh hơn; pool mỏng nên nới hợp lý, nhưng đừng đẩy trượt giá quá cao chỉ để khớp.

### 6. Nhập hoặc tạo ví

Nhấp 「Tạo ví」hoặc 「Nhập ví」:

* **Tạo ví**: điền số lượng rồi nhấp 「Tạo」, ví mã hóa lưu trên máy, tạo xong xuất khóa riêng sao lưu ngay;
* **Nhập ví**: mỗi dòng một khóa riêng.

Mỗi ví giữ ít nhất 0.001 BNB làm Gas.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-02.png" alt=""><figcaption><p>Quản lý ví: nhập khóa riêng hoặc tạo ví mới</p></figcaption></figure>

### 7. Điền số lượng bán từng dòng

Ở cột 「Số lượng bán (ký hiệu)」điền cho từng ví; số lượng giống nhau dùng 「Áp dụng cho tất cả」, muốn bán hết nhấp 「Tối đa」dòng đó. Mỗi dòng đều phải điền.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-03.png" alt=""><figcaption><p>Ba ví điền số lượng bán riêng, phí dịch vụ tổng theo bậc</p></figcaption></figure>

### 8. Nhấp 「Bán một cú nhấp」

Trang lần lượt **lấy báo giá → lấy nonce → mô phỏng cả bó → ký cục bộ → gửi bundle → chờ đóng gói**. Mô phỏng không qua sẽ dừng trước khi ký, không mất tiền.

Thành công thì 「Trạng thái」hiển thị **Đã lên chuỗi**, bên dưới liệt kê approve, bán từng ví và phí dịch vụ ví thứ 1 trả.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-04.png" alt=""><figcaption><p>Bán thành công: approve, bán và phí dịch vụ đã lên chuỗi cùng bó</p></figcaption></figure>

## Kết quả và lưu ý

* Nhiều địa chỉ bán cùng khối, giảm tác động giá của lệnh lớn; không bảo đảm bán giá cao nhất.
* Phí dịch vụ 0.008 BNB/địa chỉ (≤10), trên 10 tính 0.005 BNB/địa chỉ, ví thứ 1 trả chung; mỗi ví để thêm khoảng 0.001 BNB Gas.
* V3 phải chọn đúng Fee Tier (0.01% / 0.05% / 0.25% / 1%), chọn sai sẽ không đọc được báo giá.
* Mô phỏng không qua thì không lên chuỗi, không trừ phí dịch vụ; pool mỏng nới trượt giá hợp lý, đừng đẩy quá cao.
* Khóa riêng chỉ ký cục bộ; dùng ví mới chuyên dụng, bán xong thay ngay.

## Câu hỏi thường gặp

### Q: Xác định Fee Tier thế nào?

**A:** Vào PancakeSwap mở trang pool của token, xem mức phí (0.01%, 0.05%, 0.25% hoặc 1%) và chọn cùng mức trên trang. Chọn sai thường biểu hiện 「không đọc được báo giá」.

### Q: Chọn V3 hay V2?

**A:** Xem thanh khoản token ở pool nào. V3 là pool thanh khoản tập trung chia theo mức phí; V2 là pool chuẩn mức phí cố định. Chọn nhầm DEX sẽ không đọc được báo giá.

### Q: Vì sao có giao dịch approve?

**A:** Khi ví chưa approve token cho route V3, hệ thống tự approve trước rồi bán; approve và bán đều hiện trong danh sách kết quả.

### Q: Phí dịch vụ tính thế nào?

**A:** Từ 10 địa chỉ trở xuống 0.008 BNB/địa chỉ, trên 10 địa chỉ tính 0.005 BNB/địa chỉ, ví thứ 1 trả chung; mỗi ví để thêm khoảng 0.001 BNB Gas.

### Q: Khóa riêng có an toàn không?

**A:** Khóa riêng chỉ ký cục bộ, không tải lên máy chủ. Nên dùng ví mới chuyên dụng, bán xong thay ngay.
