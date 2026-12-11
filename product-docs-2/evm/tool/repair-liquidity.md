---
description: "Nhập tổng dự trữ mục tiêu, hợp đồng chỉ bù phần chênh để đưa pool V2 về mức mong muốn."
---

# Sửa thanh khoản: đưa pool V2 về dự trữ mục tiêu

Sửa thanh khoản không điền 「thêm bao nhiêu」mà là 「pool cuối cùng phải có bao nhiêu」. Hợp đồng đọc dự trữ on-chain, chỉ bù phần 「mục tiêu − hiện tại」, LP dư mint cho ví hiện tại; mục tiêu nhỏ hơn dự trữ hiện tại sẽ rollback.

## Chuẩn bị

1. Mở công cụ sửa thanh khoản: [https://www.gtokentool.com/tool/liquidity?chainId=56](https://www.gtokentool.com/tool/liquidity?chainId=56), chuyển thanh mạng sang chuỗi của pool.
2. Chuẩn bị địa chỉ token và xác nhận factory cùng coin phía bên kia: `Factory V2` chọn PancakeSwap V2 / FistSwap, `Coin` chọn BNB (coin gốc), USDT, USD1, BUSD, U, DOGE, FIST.
3. Trong ví chuẩn bị **hai bên token** (phần chênh) và Gas; bên coin gốc trả bằng `msg.value`, bên token tự approve trước giao dịch, hạn mức theo phần chênh lần này.

## Các bước thao tác

### 1. Chọn factory, coin, điền địa chỉ token và dự trữ mục tiêu

Chọn `Factory V2` và `Coin (phía còn lại của pool)`, rồi trong 「Địa chỉ token (ERC-20)」điền địa chỉ token còn lại trong pool. Điền xong bên dưới hiển thị tên, ký hiệu và độ chính xác; địa chỉ chép sai sẽ thấy ngay.

Hai ô `Dự trữ mục tiêu` là **tổng cuối cùng** của pool, không phải số thêm lần này; dòng 「Hiện tại …」bên dưới là dự trữ on-chain. Điền xong nhấp `Đọc pool và tính chênh lệch` — phải bấm lại lần nữa thì 「Chi tiết tính toán」mới cập nhật theo mục tiêu mới.

<figure><img src="../../.gitbook/assets/en-tool-fix-form.png" alt=""><figcaption><p>Chọn factory, coin, điền tổng dự trữ mục tiêu</p></figcaption></figure>

### 2. Kiểm tra chi tiết tính toán

「Chi tiết tính toán」chốt phần chênh: địa chỉ cặp, dự trữ hiện tại, dự trữ mục tiêu, cần bổ sung lần này, LP dự kiến và giá (giá không đổi khi tỷ lệ mục tiêu gần tỷ lệ hiện tại). Chênh lệch lấy từ `calculateTokenAmount` on-chain, trang cũng tính cục bộ để đối chiếu; hai bên lệch nhau trang sẽ nhắc kiểm tra trước, không tiếp tục.

<figure><img src="../../.gitbook/assets/en-tool-fix-calc.png" alt=""><figcaption><p>Dự trữ hiện tại, mục tiêu và phần cần bổ sung</p></figcaption></figure>

### 3. Thực hiện sửa thanh khoản

Thẻ 「Thực hiện」liệt kê số dư hai bên; dòng thiếu sẽ đánh đỏ. Nhấp `Thực hiện sửa thanh khoản`, tiến trình lần lượt: bước 1 approve token cho hợp đồng sửa, nếu bên kia cũng là token thì bước 2 approve coin, cuối cùng gửi giao dịch sửa thanh khoản. Bên coin gốc trả bằng `msg.value`, không cần approve.

<figure><img src="../../.gitbook/assets/en-tool-fix-exec.png" alt=""><figcaption><p>Thiếu số dư sẽ đánh đỏ để tránh bấm xong mới thất bại</p></figcaption></figure>

## Kết quả và lưu ý

* Sửa thành công trang hiển thị 「Sửa thành công」và mã giao dịch, tự đọc lại pool; đối chiếu 「Dự trữ hiện tại」lần nữa là giá trị mục tiêu mới.
* `LP dự kiến` là ước lượng; số thực tế chịu ảnh hưởng phí, lấy theo biên lai và số dư LP.
* Mục tiêu phải lớn hơn dự trữ hiện tại, nếu không hợp đồng rollback; chỉ muốn kiểm tra pool có thể chưa điền mục tiêu, lần đó không tính chênh lệch.
* Tỷ lệ hai bên phải điền theo cùng một giá; điền lệch tỷ lệ tức là tự đẩy giá.
* Chuỗi chưa triển khai hợp đồng sửa sẽ báo 「Chuỗi hiện tại chưa triển khai hợp đồng sửa thanh khoản」; chuyển sang chuỗi hỗ trợ.

## Câu hỏi thường gặp

### Q: Dự trữ mục tiêu là số cần thêm à?

**A:** Không. Đó là tổng sau khi sửa; trang tự tính 「mục tiêu − hiện tại」.

### Q: Sửa có đổi giá pool không?

**A:** Hai bên bù cùng tỷ lệ nên giá gần như không đổi; tỷ lệ mục tiêu hai bên lệch giá thị trường thì tức là chủ động đẩy giá.

### Q: Có phải rút thanh khoản rồi thêm lại không?

**A:** Không. Hợp đồng chỉ bù phần chênh và mint LP tương ứng cho bạn, bỏ hai bước rút rồi tạo lại.

### Q: Vì sao nút bị xám?

**A:** Chưa đọc được pool, chưa tính ra chênh lệch, hoặc mục tiêu nhỏ hơn dự trữ hiện tại. Sửa mục tiêu rồi nhấp lại `Đọc pool và tính chênh lệch`.
