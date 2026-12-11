---
description: "Nhanh chóng lọc snapshot người nắm giữ token, tham khảo dữ liệu để quản lý vốn hóa hoặc airdrop marketing quy mô lớn"
---

# Snapshot token

**Công cụ snapshot token của GTokenTool** dành cho dự án, nhà phát triển và người vận hành cộng đồng, trích xuất chính xác địa chỉ nắm giữ và số dư tại một chiều cao khối. Công cụ có đặc điểm **hiệu quả, ổn định, thao tác đơn giản, dữ liệu minh bạch**, hỗ trợ xuất chi tiết on-chain một lần. Đây là công cụ cần thiết cho airdrop, lọc danh sách trắng, chia thưởng người giữ và bỏ phiếu quản trị cộng đồng.

## Chuẩn bị

* Chuẩn bị địa chỉ hợp đồng token.
* Xác nhận khối hoặc thời điểm snapshot (theo hiển thị trên trang).
* Công cụ chỉ đọc, không cần kết nối ví.

## Các bước thao tác

### 1. Kết nối mạng chính và điền token

Mở [Snapshot token](https://gtokentool.com/tool/snapshot?chainId=56), kết nối ví, điền địa chỉ hợp đồng token cần snapshot; cần snapshot theo khối lịch sử thì điền số khối.

<figure><img src="../.gitbook/assets/batch2-snap-token.png" alt=""><figcaption><p>Điền địa chỉ token, số khối không bắt buộc</p></figcaption></figure>

### 2. Nhấp 「Tra cứu」

Tra cứu đọc địa chỉ nắm giữ và số dư, kết quả hiển thị trong danh sách bên dưới.

<figure><img src="../.gitbook/assets/batch2-snap-result.png" alt=""><figcaption><p>Kết quả: địa chỉ nắm giữ và số dư</p></figcaption></figure>

### 3. Lọc danh sách

Lọc theo số lượng nắm giữ, địa chỉ… để bỏ các địa chỉ không cần.

<figure><img src="../.gitbook/assets/batch2-snap-table.png" alt=""><figcaption><p>Lọc danh sách người nắm giữ</p></figcaption></figure>

### 4. Snapshot ngay và xuất

Xác nhận danh sách rồi nhấp 「Snapshot ngay」, xuất được bảng để airdrop hoặc chia thưởng sau này.

<figure><img src="../.gitbook/assets/batch2-snap-bottom.png" alt=""><figcaption><p>Snapshot ngay và xuất danh sách</p></figcaption></figure>

## Kết quả và lưu ý

* Snapshot xuất địa chỉ nắm giữ và số dư tại một khối, thường dùng cho danh sách airdrop.
* Kết quả là dữ liệu on-chain, chỉ đọc, không mất phí.
* Kiểm tra địa chỉ token và khối snapshot trước khi xuất.

## Câu hỏi thường gặp

### Q: Snapshot token là tính năng gì?

**A:** Chụp số dư của mọi địa chỉ nắm giữ tại chiều cao khối chỉ định, dùng cho airdrop, chia thưởng, thống kê danh sách trắng…

### Q: Snapshot hỗ trợ token nào?

**A:** Hỗ trợ mọi token BEP20 chuẩn trên BSC; nhập địa chỉ hợp đồng là snapshot được.

### Q: Snapshot có cần approve hoặc tốn Gas không?

**A:** Không; đây là truy vấn chỉ đọc on-chain, không chuyển khoản, không lên chuỗi, không phí.

### Q: Kết quả snapshot có chính xác không?

**A:** Dữ liệu đọc trực tiếp từ thông tin khối on-chain, chính xác và đối chiếu được với BscScan.

### Q: Xuất kết quả snapshot được không?

**A:** Hỗ trợ xuất bảng Excel, gồm địa chỉ ví, số dư ví, số lượng nắm giữ…
