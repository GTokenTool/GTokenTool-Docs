---
description: "Tạo token trên Four.meme và mua lần đầu bằng nhiều ví trong cùng khối. Hỗ trợ upload logo, tùy chỉnh thuế và đặt số tiền mua từng ví."
---

# Hướng dẫn tạo token FOUR và mua theo bó

**Khu vực Four của GTokenTool** đóng gói “tạo token Four.meme”và “mua lần đầu bằng nhiều ví”thành một bó giao dịch: lệnh tạo và lệnh mua các ví cố gắng rơi vào cùng khối, giảm cửa sổ front-run giữa tạo và mua đầu.

Toàn bộ quy trình **không cần kết nối ví trình duyệt**; thanh toán và tạo đều do ví bạn nhập hoặc tạo trong trang thực hiện, khóa riêng chỉ ký cục bộ.

## Video hướng dẫn

{% embed url="https://youtu.be/Z6dwlMSAwb0?si=6PkKVAq0GoyS4xI9" %}

## Chuẩn bị

1. Một máy tính hoặc điện thoại.
2. Ví BSC ([Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Nhiều địa chỉ ví **hoàn toàn mới**: ít nhất 1 ví (tạo và thanh toán); muốn nhiều ví cùng mua đầu thì chuẩn bị thêm.
4. Ví thứ 1 chuẩn bị đủ BNB: phí dịch vụ + phí tạo + Gas; các ví còn lại để dư khoảng 0.001 BNB Gas.
5. Số tiền mua của từng ví (BNB hoặc coin bể gốc đã chọn).

{% hint style="info" %}
Tên token, địa chỉ và số dư trong ảnh chỉ để minh họa; khi thao tác hãy thay bằng token và ví của bạn.
{% endhint %}

## Các bước thao tác

### 1. Mở khu vực Four và xác nhận mạng

Vào `https://www.gtokentool.com/bundle`, xác nhận mạng ở góc phải trên là **BNB Chain**.

Khu vực Four chỉ dùng trên mạng chính BNB Chain; nếu đầu trang hiện nhắc “chỉ BNB Chain”thì chuyển mạng trước.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-01.png" alt=""><figcaption><p>Khu vực Four: tạo token Four.meme và cho nhiều ví mua đầu cùng khối</p></figcaption></figure>

### 2. Điền thông tin token và upload logo

Trong “Thông tin token”điền:

* **Logo URL**: dán liên kết ảnh `static.four.meme` lấy được sau khi upload trên Four.meme, xem [Hướng dẫn upload logo FOURMEME](fourmeme-upload-logo.md). Hỗ trợ JPG / PNG / GIF / SVG, khuyến nghị ảnh không quá 1 MB.
* **Tên token**: ví dụ `Four Demo`.
* **Ký hiệu**: ví dụ `FOURDEMO`.
* **Mô tả**: một câu giới thiệu coin.
* **Website / X / Telegram**: không bắt buộc, điền sẽ ghi vào tham số tạo.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-02.png" alt=""><figcaption><p>Điền thông tin token, upload logo, liên kết xã hội không bắt buộc</p></figcaption></figure>

### 3. Chọn coin bể gốc

“Coin bể gốc”mặc định **BNB**, mua trực tiếp bằng BNB; cũng có thể chọn USDT, USD1, BUSD, U, DOGE, FIST trong danh sách hoặc dán địa chỉ hợp đồng token.

Bên phải hiển thị tổng quyên góp, mức đầu tiên và bậc giá của bể này; tham số khác nhau theo bể, lấy theo hiển thị trên trang.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-03.png" alt=""><figcaption><p>Chọn coin bể gốc, bên phải hiển thị tổng quyên góp và bậc giá</p></figcaption></figure>

### 4. Đặt thuế (tùy chọn)

Không bật thuế là token chuẩn, mua bán không trừ thuế. Cần token có thuế thì chọn “Bật thuế”và điền:

* **Thuế mua / thuế bán**: 1%–10%.
* **Nơi đến của thuế**: ví (marketing/quyên góp), đốt, chia thưởng, hoàn lưu (thêm thanh khoản) — **tổng phải bằng 100%**.
* **Địa chỉ nhận phần ví**: bắt buộc khi phần ví khác 0.
* **Số nắm tối thiểu để chia thưởng**: phải giữ trên mức này mới nhận chia thưởng, tối thiểu 10,000 token.

Trang hiển thị thời gian thực “Tổng hiện tại x%”; chỉ khi bằng 100% mới gửi được.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-04.png" alt=""><figcaption><p>Bật thuế thì tổng bốn phần phải bằng 100%</p></figcaption></figure>

### 5. Nhập hoặc tạo ví

Trong “Ví hàng loạt”nhấp “Tạo ví”hoặc “Nhập ví”:

* **Tạo ví**: điền số lượng rồi nhấp “Tạo”, ví được mã hóa lưu trong trình duyệt máy; tạo xong xuất khóa riêng sao lưu ngay.
* **Nhập ví**: mỗi dòng một khóa riêng.

Lưu ý:

* Mọi ví dùng **địa chỉ hoàn toàn mới**;
* Ví thứ 1 chịu tạo và trả toàn bộ phí dịch vụ, số dư phải đủ;
* Mỗi ví để dư khoảng 0.001 BNB làm Gas mua;
* Khóa riêng chỉ ký cục bộ, không tải lên, không ghi ra đĩa; xong nên thay ví.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05a.png" alt=""><figcaption><p>Quản lý ví: nhập khóa riêng hoặc tạo ví mới</p></figcaption></figure>

### 6. Đặt số tiền mua từng ví

Điền từng dòng ở cột “Số tiền mua (BNB)”. Số lượng giống nhau dùng “Số tiền mua đồng nhất”+“Áp dụng cho tất cả”; muốn mua hết theo số dư nhấp “Tối đa”dòng đó.

Trang tổng hợp “Tổng mua”và phí dịch vụ. Ví dụ 3 ví sẽ phát **5 lệnh**: tạo + phí dịch vụ + 3 lệnh mua.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05.png" alt=""><figcaption><p>Tạo 3 ví, điền số tiền mua từng dòng</p></figcaption></figure>

### 7. Nhấp “Tạo và mua đầu”

Xác nhận phí dịch vụ và tổng mua đúng rồi nhấp “Tạo và mua đầu”. Trang lần lượt thực hiện:

1. Ký đăng nhập API Four;
2. Upload logo (nếu chọn ảnh cục bộ);
3. Chuẩn bị tham số tạo;
4. Tính địa chỉ token sẽ sinh ra lần này;
5. Mô phỏng cả bó: lệnh nào không qua là dừng, không mất tiền;
6. Ký cục bộ và gửi giao dịch.

Thành công thì bên dưới hiển thị **địa chỉ hợp đồng token** vừa tạo, có thể sao chép hoặc nhấp “Đến bot vốn hóa”để tiếp tục với địa chỉ này.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-06.png" alt=""><figcaption><p>Xác nhận phí dịch vụ và tổng mua, nhấp tạo và mua đầu</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-four-create-created.png" alt=""><figcaption><p>Tạo thành công: hiển thị địa chỉ token và các bước đã xong</p></figcaption></figure>

## Kết quả và lưu ý

* Tạo, phí dịch vụ và lệnh mua đầu các ví cố gắng rơi vào cùng khối; thường xác nhận trong 1–2 phút, nhưng không bảo đảm mua giá thấp nhất.
* Phí dịch vụ theo bậc địa chỉ: ≤10 địa chỉ 0.03 BNB/địa chỉ, >10 địa chỉ 0.005 BNB/địa chỉ, ví thứ 1 trả chung; phí tạo, tiền mua và Gas từng ví tính riêng.
* Mô phỏng cả bó, lệnh nào không qua là dừng, không mất tiền; thành công nhớ lưu địa chỉ hợp đồng token hiển thị trên trang.
* Token có thuế: bốn phần phân bổ phải bằng 100%, sau khi tạo rất khó đổi; kiểm tra lại trước khi gửi.
* Khóa riêng chỉ ký cục bộ; dùng ví mới hoàn toàn và thay ngay sau khi tạo xong.

## Câu hỏi thường gặp

### Q: Tính năng này thu phí thế nào?

**A:** Thu theo bậc: từ 10 địa chỉ trở xuống **0.03 BNB/địa chỉ**, trên 10 địa chỉ tính **0.005 BNB/địa chỉ**, ví thứ 1 trả chung. Phí tạo, tiền mua và Gas từng ví tính riêng.

### Q: Cần chuẩn bị bao nhiêu BNB?

**A:** Ví thứ 1 phải đủ “toàn bộ phí dịch vụ + phí tạo + tiền mua của mình + Gas”; các ví khác chuẩn bị “tiền mua + khoảng 0.001 BNB Gas”. Có thể đối chiếu “Tổng phí dịch vụ”và “Tổng mua”trên trang.

### Q: Vì sao báo “mô phỏng thất bại”?

**A:** Thường do một ví thiếu BNB, thiếu số dư coin bể gốc hoặc phân bổ thuế không bằng 100%. Trang chỉ rõ lệnh thứ mấy không qua; bổ sung theo nhắc rồi thử lại, giai đoạn mô phỏng không mất tiền.

### Q: Tạo xong xem token ở đâu?

**A:** Trang hiển thị địa chỉ hợp đồng token, có thể sao chép sang Four.meme hoặc trình duyệt khối để xem. Đường cong của Four.meme đạt 100% sẽ chuyển sang PancakeSwap; quy tắc cụ thể theo Four.meme chính thức.

### Q: Chọn token chuẩn hay token có thuế?

**A:** Không cần thuế giao dịch thì để “Bật thuế”không chọn; cần marketing, chia thưởng, đốt hoặc hoàn lưu mới bật. Bốn phần phân bổ thuế phải tổng 100%.

### Q: Khóa riêng có an toàn không?

**A:** Khóa riêng chỉ ký cục bộ trong trình duyệt, không tải lên máy chủ. Dùng ví mới chuyên dụng, thay ngay sau khi tạo xong, không thao tác trên ví giữ tài sản lâu dài.
