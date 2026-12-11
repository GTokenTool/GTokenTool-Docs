---
description: "Đồng bộ bán token sàn nội bộ FOUR.MEME qua nhiều địa chỉ, mỗi ví đặt số lượng riêng, đóng gói một lần vào cùng khối để tránh bán lớn đè giá."
---

# Hướng dẫn bán FOUR một cú nhấp

**Bán một cú nhấp của GTokenTool** đưa token trong nhiều ví vào cùng một bó giao dịch để bán: mỗi ví điền số lượng bán riêng, approve, bán và phí dịch vụ gửi cùng nhau, cố gắng rơi vào cùng khối. Bài này lấy token sàn nội bộ FOUR.MEME làm ví dụ; token đã tốt nghiệp sang PancakeSwap hãy dùng [Hướng dẫn bán PancakeSwap V2](pancakeswap-v2-sell.md) hoặc [Hướng dẫn bán PancakeSwap V3](pancakeswap-v3-sell.md).

## Chuẩn bị

1. Một máy tính hoặc điện thoại.
2. Ví BSC ([Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Địa chỉ token FOUR.MEME cần bán, token vẫn giao dịch trên sàn nội bộ.
4. Khóa riêng các ví giữ token, mỗi ví để dư BNB Gas.

## Các bước thao tác

### 1. Mở trang và xác nhận mạng

Vào `https://www.gtokentool.com/FourSell?chainId=56`, xác nhận mạng ở góc phải trên là **BNB Chain**.

Trang này **không cần kết nối ví**: ví thêm bằng nhập khóa riêng hoặc tạo trực tiếp, khóa riêng chỉ dùng trên máy.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Trang bán một cú nhấp: góc phải trên xác nhận BNB Chain</p></figcaption></figure>

### 2. Điền địa chỉ token và chọn FOUR.MEME

Điền địa chỉ hợp đồng token cần bán vào 「Địa chỉ token」. Đọc được hợp đồng thì bên dưới hiển thị **tên token, ký hiệu và độ chính xác** để xác nhận đúng coin.

Sau đó trong 「Chọn DEX」nhấp **FOUR.MEME**. Trang kiểm tra token còn pool đang giao dịch trên FOUR.MEME không; thấy 「Đã tìm thấy pool của token này trên FOUR.MEME」thì route dùng được.

Nếu báo 「token này đã tốt nghiệp khỏi FOUR.MEME」nghĩa là sàn nội bộ đã đóng, hãy chọn **SWAP(V2)** hoặc **SWAP(V3)**.

<figure><img src="../.gitbook/assets/kunbang-four-sell-01.png" alt=""><figcaption><p>Điền địa chỉ token, chọn FOUR.MEME và xác nhận pool dùng được</p></figcaption></figure>

### 3. Đặt trượt giá

「Cài đặt trượt giá」mặc định 10%, quyết định mỗi ví chấp nhận tối thiểu bao nhiêu giá trị khớp: hệ thống lấy báo giá chiết khấu làm mức khớp tối thiểu, thấp hơn thì không khớp.

Meme coin biến động mạnh, trượt giá quá nhỏ dễ thất bại; nhưng cũng đừng đẩy gần 100% chỉ để khớp, có thể khớp giá rất tệ.

### 4. Nhập hoặc tạo ví

Nhấp 「Tạo ví」hoặc 「Nhập ví」để mở quản lý ví.

* **Tạo ví**: điền số lượng rồi nhấp 「Tạo」, ví mới được mã hóa lưu trong trình duyệt máy. Tạo xong nhấp 「Xuất khóa riêng」sao lưu ngay; xóa cache, đổi thiết bị hoặc cài lại trình duyệt sẽ không tìm lại được.
* **Nhập ví**: mỗi dòng một khóa riêng, dán vào ô 「Nhập khóa riêng」.

Nhập xong đóng hộp thoại, ví sẽ hiện trong bảng bên dưới. Mỗi ví giữ ít nhất 0.001 BNB làm Gas.

<figure><img src="../.gitbook/assets/kunbang-four-sell-02.png" alt=""><figcaption><p>Quản lý ví: nhập khóa riêng hoặc tạo ví mới</p></figcaption></figure>

### 5. Điền số lượng bán từng dòng

Ở cột 「Số lượng bán (ký hiệu)」điền riêng cho từng ví.

* Số lượng giống nhau: điền một số vào 「Số lượng bán đồng nhất」rồi nhấp 「Áp dụng cho tất cả」.
* Muốn bán hết ví nào: nhấp 「Tối đa」dòng đó, điền theo số dư token hiện tại.
* Mỗi dòng đều phải điền; dòng để trống sẽ được nhắc đích danh ví nào chưa điền.

「Tổng bán」phía trên bảng tổng hợp số lượng tất cả ví; kiểm tra tổng không nhập sai.

<figure><img src="../.gitbook/assets/kunbang-four-sell-03.png" alt=""><figcaption><p>Ba ví điền số lượng bán riêng, phí dịch vụ tổng theo bậc</p></figcaption></figure>

### 6. Nhấp 「Bán một cú nhấp」

Sau khi nhấp, trang thực hiện theo thứ tự:

1. **Lấy báo giá**: đọc báo giá hiện tại cho số lượng bán từng ví làm mức khớp tối thiểu;
2. **Lấy nonce**: đọc nonce kế tiếp từng ví;
3. **Mô phỏng cả bó**: mô phỏng trước, lệnh nào không qua là dừng, không mất tiền;
4. **Ký cục bộ**: ký từng giao dịch trên máy;
5. **Gửi bundle / chờ đóng gói**: đưa cả bó cho node bundle, chờ vào khối.

Thành công thì 「Trạng thái」thành **Đã lên chuỗi**, bên dưới liệt kê từng giao dịch trong bó (approve, bán từng ví và phí dịch vụ ví thứ 1 trả), mỗi mã có thể nhấp 「Trình duyệt khối」để xem.

<figure><img src="../.gitbook/assets/kunbang-four-sell-04.png" alt=""><figcaption><p>Bán thành công: approve, bán và phí dịch vụ đã lên chuỗi cùng bó</p></figcaption></figure>

## Kết quả và lưu ý

* Nhiều địa chỉ bán cùng khối, giảm tác động giá của một lệnh lớn; đây là giảm tác động, không bảo đảm bán giá cao nhất.
* Phí dịch vụ 0.008 BNB/địa chỉ (≤10), trên 10 tính 0.005 BNB/địa chỉ, ví thứ 1 trả chung; mỗi ví để thêm khoảng 0.001 BNB Gas.
* Mô phỏng không qua thì không lên chuỗi, không trừ phí dịch vụ; sửa số dư, approve hoặc báo giá theo hướng dẫn trên trang.
* Token sàn nội bộ FOUR dùng trang FOUR; đã tốt nghiệp PancakeSwap V2/V3 dùng bán một cú nhấp V2/V3 tương ứng.
* Khóa riêng chỉ ký cục bộ; dùng ví mới chuyên dụng, bán xong thay ngay.

## Câu hỏi thường gặp

### Q: Có cần kết nối ví trước không?

**A:** Không. Bán một cú nhấp dùng khóa riêng đã nhập (hoặc ví tạo trên máy), không phụ thuộc kết nối ví trình duyệt.

### Q: Vì sao danh sách thành công vẫn có 「giao dịch approve」?

**A:** Nếu ví chưa approve token cho hợp đồng bán, hệ thống tự gửi một lệnh approve trước rồi gửi lệnh bán. Cả approve và bán đều nằm trong kết quả, đây là quy trình bình thường.

### Q: Phí dịch vụ tính thế nào?

**A:** Từ 10 địa chỉ trở xuống 0.008 BNB/địa chỉ, trên 10 địa chỉ tính 0.005 BNB/địa chỉ, ví thứ 1 trả chung. Mỗi ví tự giữ khoảng 0.001 BNB Gas.

### Q: Khóa riêng có an toàn không?

**A:** Khóa riêng chỉ ký cục bộ trong trình duyệt, không tải lên máy chủ. Vẫn nên dùng ví mới chuyên dụng, bán xong thay ngay, không thao tác trên ví giữ tài sản lâu dài.

### Q: Báo 「không đọc được báo giá」thì làm sao?

**A:** Trước hết xác nhận chọn đúng DEX: token FOUR còn sàn nội bộ dùng **FOUR.MEME**, đã tốt nghiệp dùng **SWAP(V2)/(V3)**. Nếu DEX đúng, thường do pool quá mỏng hoặc node tạm thời không đọc được, thử lại sau.

### Q: Tối đa bao nhiêu ví?

**A:** Tối đa 46 ví. Càng nhiều ví, một lần đóng gói càng nhiều lệnh; nên thử lượng nhỏ trước.
