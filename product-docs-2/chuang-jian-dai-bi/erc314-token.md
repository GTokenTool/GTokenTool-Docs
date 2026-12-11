---
description: "Chuẩn token thử nghiệm giao dịch bằng chuyển khoản, không cần swap, có thời gian chờ chống kẹp giá"
---

# Token ERC314

## Video hướng dẫn

{% embed url="https://youtu.be/EJruZv9vP_w" %}

## 1. Giới thiệu

Giao thức 314 là một chuẩn token thử nghiệm mới, nhằm giảm phí giao dịch cao và quy trình approve rườm rà. Khác với Swap truyền thống, giao thức 314 hiện thực hóa kiểu 「chuyển khoản chính là giao dịch」.

* Mua: người dùng chuyển BNB vào địa chỉ hợp đồng là nhận được token
* Bán: người dùng chuyển token vào địa chỉ hợp đồng là nhận được BNB
* Thời gian chờ giao dịch: người dùng chỉ giao dịch được một lệnh trong 30 giây
* Khóa pool: trong phạm vi khối đã đặt, dự án không rút được pool

## 2. Các bước thao tác

Gợi ý: hãy cài tiện ích MetaMask trước, hướng dẫn: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

### (1) Kết nối ví

Vào trang tạo: [https://token.gtokentool.com/#/](https://token.gtokentool.com/#/), nhấp góc phải trên, kết nối ví MetaMask và chuyển sang mạng chính (ví dụ ở đây dùng testnet BSC).

Lưu ý: chuỗi mặc định là chuỗi mà ví đang ở.

Xong sẽ thấy 「địa chỉ ví」của bạn như hình dưới:

<figure><img src="https://lh7-us.googleusercontent.com/2gNL5Tmk66SC-5n-yP0q19PqA9mMByVVBFVPL06RtlpuPGp4dEzc1c7pNFsAV9SFE-9jfi-XGST3CXL4XZ524Jd2rHHPLsjaObZ-2doNmmVO4DZvMmjZDrlrcwKdYdLDnH4a9hUHSpjFIUreeHG3dF4" alt=""><figcaption><p>Kết nối ví</p></figcaption></figure>

### (2) Chọn chế độ token

Nhấp hộp thả xuống, chọn 「ERC314」.

<figure><img src="https://lh7-us.googleusercontent.com/qvc8KnVqywG9WzZDdcABeWpjHI5qO6CEHBQbDGj4r3lxOMc7HRcIUpQeqBqp-OecfoB6W6m2fbnxEX1OuJfHmIPE1PKqx_9oI9DZGUrUTJfRWHC-2dmQi6oOytQRWcorwnctEYmX3mEAlXYV5Pd4PlI" alt=""><figcaption><p>Chọn ERC314</p></figcaption></figure>

### (3) Điền thông tin token

Lần lượt điền thông tin token, giả sử tạo token tên 「G TOKEN」với các giá trị:

* **Tên đầy đủ:** G TOKEN
* **Ký hiệu:** G T
* **Độ chính xác:** 18 (số chữ số sau dấu thập phân)
* **Tổng cung:** 10000 (số lượng token)
* **Phí marketing (%):** 2 (phải là số nguyên)
* **Phí đốt (%):** 2 (phải là số nguyên)
* **Địa chỉ ví marketing:** 0x89ed16F6BCb78d05d38E4765C10CF89e2a782D77
* **Số dư token thanh khoản:** 2000 (lượng token thêm vào pool, không vượt tổng cung)
* **Khóa N giờ:** 37025
* **Phí chia thưởng người giữ (%):** 3 (phải là số nguyên)
* **Số token tối thiểu để chia thưởng:** 1000
* **Đốt bể gốc mỗi giờ (‰):** 5

<figure><img src="https://lh7-us.googleusercontent.com/8b8YwuccKdRGR7aP1j0k-ae-xjdyBDw7Ylspd1UZQxkG86WRUVu49i5MNrK_ELZVMN3nT9rgsuXcSGAar794UxHt2rLLULRwZ9ovb1BLUmQFREvBTo2qtaAOWrej4rQOCxFalzf9LgOJfAACh_KEaHk" alt="" width="563"><figcaption><p>Điền thông tin token</p></figcaption></figure>

Điền xong, nhấp 「`Tạo token`」và trả phí gas là hoàn tất.

## Câu hỏi thường gặp

### Q: Vì sao chuyển khoản được mà không giao dịch được?

**A:** Sau khi tạo token, token chỉ chuyển khoản được, chưa giao dịch được. Muốn giao dịch, cần vào PancakeSwap tạo bể thanh khoản. Hướng dẫn: [https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity](https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity)

### Q: Ví marketing chia thưởng bằng coin nào?

**A:** Ví marketing và chia thưởng người giữ dùng coin Gas của chuỗi (trên BSC là BNB).

### Q: Từ bỏ quyền rồi, chức năng ví marketing còn không?

**A:** Nếu ví marketing và ví quyền là cùng một địa chỉ, sau khi từ bỏ quyền vẫn dùng được chức năng ví marketing, vẫn thêm/rút pool và kiểm soát thanh khoản được.

### Q: Giá token khởi điểm tính thế nào?

**A:** Giá khởi điểm = 「Số dư token thanh khoản」: 「Lượng BNB nạp lần đầu」

### Q: Giao thức 314 dùng USDT hoặc WBNB giao dịch/ghép cặp được không?

**A:** Không hỗ trợ; giao thức 314 chỉ giao dịch bằng BNB.

### Q: Vì sao Ave không hiển thị nến?

**A:** Ave có độ trễ; sau khi thêm pool cần giao dịch vài lệnh mới hiển thị nến.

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
