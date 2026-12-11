---
description: "Xem khóa token và khóa LP mà ví đã tạo: mở khóa, gia hạn, khóa thêm lượng."
---

# Lịch sử khóa của tôi: mở, gia hạn và khóa thêm

Khóa token và khóa LP sau khi tạo đều vào 「Lịch sử khóa của tôi」. Trang tổng hợp mọi bản ghi bạn tạo theo ví; lượng khóa, đã mở, thời điểm mở và trạng thái đọc trực tiếp từ hợp đồng on-chain.

## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
2. Kết nối đúng ví đã tạo khóa và chuyển sang mạng tương ứng.
3. Bản ghi khóa thống kê riêng theo ví và chuỗi; đổi ví hoặc đổi mạng đều không thấy.

## Các bước thao tác

### 1. Mở trang và kết nối ví

Mở [https://www.gtokentool.com/lockrecords?chainId=56](https://www.gtokentool.com/lockrecords?chainId=56), kết nối ví đã tạo khóa và chọn mạng tương ứng.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Lịch sử khóa: khóa token và khóa LP cùng liệt kê</p></figcaption></figure>

Danh sách hiển thị đồng thời khóa token và khóa LP, gồm số bản ghi, loại, địa chỉ token hoặc LP, tên khóa, lượng khóa, đã mở, thời điểm mở và trạng thái.

Nếu danh sách trống, xác nhận đang kết nối đúng ví tạo khóa và mạng ở góc phải trên cũng đúng.

### 2. Tìm bản ghi

Nhập đầy đủ địa chỉ token hoặc LP vào ô tìm kiếm, nhấp `Tìm`, chỉ xem bản ghi khóa của token/LP đó. Nhấp `Quay lại tất cả` để khôi phục danh sách đầy đủ.

### 3. Mở khóa

Đến thời điểm mở, trạng thái bản ghi chuyển thành có thể mở. Nhấp `Mở khóa` dòng đó, xác nhận giao dịch trong ví; token hoặc LP đã khóa trở về ví hiện tại.

Chưa đến hạn sẽ không có lối mở khóa, hợp đồng cũng không hỗ trợ mở trước.

### 4. Gia hạn khóa

<figure><img src="../.gitbook/assets/en-lock-records-extend.png" alt=""><figcaption><p>Nhấp 「Tăng thời gian khóa」rồi điền thời điểm mở muộn hơn</p></figcaption></figure>

Bên phải bản ghi nhấp `Tăng thời gian khóa`, chọn thời điểm muộn hơn thời điểm mở hiện tại. Xác nhận xong, lượng khóa giữ nguyên, chỉ đẩy thời điểm mở ra sau.

### 5. Khóa thêm lượng

Bên phải bản ghi nhấp `Khóa thêm`, điền tổng lượng khóa sau khi thêm. Phần chênh lệch cần approve trước rồi mới khóa. Xác nhận xong, thời điểm mở giữ nguyên, chỉ tăng lượng khóa.

Hợp đồng chỉ hỗ trợ tăng lượng khóa, không hỗ trợ giảm; điền ít hơn lượng hiện tại sẽ bị chặn.

## Kết quả và lưu ý

* Khóa token mở xong, token về ví, chuyển khoản hoặc giao dịch bình thường.
* Khóa LP mở xong nhận lại token LP; rút pool vẫn phải làm trên DEX tương ứng.
* Gia hạn và khóa thêm chỉ tăng được, không mở sớm hay giảm lượng khóa.
* Mỗi bước đều trả Gas; trạng thái và số lượng lấy theo đọc từ hợp đồng on-chain.

## Câu hỏi thường gặp

### Q: Vì sao danh sách không có token tôi đã khóa?

**A:** Trước hết xác nhận đang kết nối đúng ví tạo khóa và chọn đúng mạng. Bản ghi khóa thống kê riêng theo ví và chuỗi; đổi ví hoặc mạng đều không thấy.

### Q: Mở sớm được không?

**A:** Không. Thời điểm mở ghi trong hợp đồng khóa, trước hạn không rút trước được.

### Q: Mở khóa xong bán ngay được không?

**A:** Khóa token mở xong, token về ví, chuyển khoản hoặc giao dịch bình thường; khóa LP mở xong nhận lại token LP, rút pool vẫn phải làm trên DEX tương ứng.

### Q: Giảm lượng khóa được không?

**A:** Không. Hợp đồng khóa chỉ hỗ trợ thêm, không hỗ trợ giảm; gia hạn cũng chỉ đổi được sang muộn hơn.

### Q: Chứng minh với cộng đồng là thanh khoản đã khóa thế nào?

**A:** Gửi địa chỉ hợp đồng khóa hoặc mã giao dịch cho cộng đồng; thời điểm mở và lượng khóa đều kiểm tra công khai được trên trình duyệt khối.
