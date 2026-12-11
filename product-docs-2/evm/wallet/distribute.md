---
description: "Phát vốn khởi động qua nhiều ví trung gian theo lô, khoảng cách ngẫu nhiên, cắt liên kết chuyển khoản trực tiếp."
---

# Chuyển ẩn danh

Chuyển ẩn danh phát vốn khởi động từ một địa chỉ có tiền cho một loạt ví mới, nhưng không để cùng một địa chỉ chuyển trực tiếp cho từng ví: tiền đi qua vài địa chỉ trung gian, số tiền và khoảng thời gian ngẫu nhiên hóa, mỗi địa chỉ một giao dịch riêng, giảm liên hệ trực quan 「một lệnh chuyển là gom chung」.

Ba bước: tạo ví trung gian → chuyển tiền → xem tiến độ.

## Chuẩn bị

1. Trang công cụ ví EVM: [https://www.gtokentool.com/wallet/distribute?chainId=56](https://www.gtokentool.com/wallet/distribute?chainId=56).
2. Khóa riêng ví xuất tiền, trong ví đủ BNB trả số chuyển, phí dịch vụ và Gas mỗi chặng.
3. Địa chỉ nhận vốn khởi động.
4. Số trung gian: thường 1–5; số tiền lớn, muốn chắc hơn có thể thêm, nhưng mỗi trung gian thêm một lần Gas và chờ.

## Các bước thao tác

### 1. Tạo ví trung gian

Trong STEP 01 điền số trung gian, nhấp 「Tạo 1 trung gian」hoặc tạo theo số lượng. Ví trung gian sinh cục bộ, không cần chuẩn bị trước.

<figure><img src="../../.gitbook/assets/en-wallet-distribute-step1.png" alt=""><figcaption><p>STEP 01: điền số trung gian và tạo ví trung gian</p></figcaption></figure>

Tạo xong trang hiển thị cụm từ khôi phục. Xác nhận đã lưu ngoại tuyến, chọn 「Tôi đã lưu cụm từ khôi phục」rồi nhấp tiếp.

<figure><img src="../../.gitbook/assets/en-wallet-distribute-generated.png" alt=""><figcaption><p>Lưu cụm từ khôi phục sau khi tạo ví trung gian</p></figcaption></figure>

### 2. Chuyển tiền

Vào STEP 02, điền:

* **Khóa riêng ví xuất tiền**: địa chỉ đang giữ số tiền này.
* **Số tiền chuyển**: chuyển bao nhiêu khỏi ví; nhấp 「Chuyển tất cả」sẽ rút sạch ví đó.
* **Địa chỉ đến**: ví nhận tiền cuối cùng hoặc địa chỉ nạp sàn.

Trang hiển thị Gas trung gian, phí dịch vụ, Gas ví xuất tiền và số dự kiến đến.

<figure><img src="../../.gitbook/assets/wallet-distribute-step2.png" alt=""><figcaption><p>STEP 02: điền ví xuất tiền, số tiền và địa chỉ đến</p></figcaption></figure>

### 3. Xem tiến độ

Nhấp 「Bắt đầu chuyển tiền」, xác nhận từng lệnh theo hướng dẫn. Vào STEP 03 xem tiến độ và trạng thái giao dịch từng chặng.

## Kết quả và lưu ý

* Mỗi địa chỉ trung gian thêm thu 0.0001 BNB, Gas mỗi chặng tính riêng; chuỗi khác thu 0.0001 coin chính.
* Càng nhiều trung gian càng khó nối chuỗi, nhưng càng chậm và đắt; thường 1–5 là đủ.
* Chỉ giảm liên hệ 「chuyển trực tiếp」, on-chain không có ẩn danh tuyệt đối; thói quen thời gian và số tiền vẫn có thể bị phân tích.
* Cụm từ khôi phục trung gian phải lưu ngoại tuyến; mất có thể không tiếp tục được, tiền kẹt ở địa chỉ trung gian.

## Câu hỏi thường gặp

### Q: Có bảo đảm hoàn toàn không truy vết được không?

**A:** Không. Nó giảm liên hệ chuyển trực tiếp trực quan nhất; phân tích on-chain vẫn có thể dùng đặc điểm khác để gom nhóm.

### Q: Cần mấy lớp trung gian?

**A:** Mặc định một lớp là đủ: tiền vào trung gian rồi trung gian phát đi. Càng nhiều lớp càng chậm và đắt.

### Q: Phí tính thế nào?

**A:** Mỗi địa chỉ trung gian thêm 0.0001 BNB, Gas mỗi chặng tính riêng; chuỗi khác tính 0.0001 coin chính.

### Q: Mất cụm từ khôi phục thì sao?

**A:** Gián đoạn có thể không tiếp tục được, tiền kẹt ở địa chỉ trung gian. Tạo xong lưu ngoại tuyến ngay, đừng chỉ để trong trình duyệt.
