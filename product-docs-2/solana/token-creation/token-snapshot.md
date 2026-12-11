---
description: Xuất miễn phí địa chỉ và dữ liệu nắm giữ token Solana, lọc theo thứ hạng hoặc số lượng nắm giữ tối thiểu, không cần kết nối ví.
---

# Snapshot token Solana

Công cụ snapshot token của GTokenTool đọc phân bố nắm giữ của một token tại thời điểm hiện tại, lọc địa chỉ nắm giữ theo điều kiện bạn đặt rồi xuất ra file xlsx. Công cụ dùng miễn phí và không cần kết nối ví.

Snapshot thường dùng để chia airdrop, xác định quyền bỏ phiếu hay danh sách thưởng, và cũng để xem mức độ tập trung nắm giữ, nhận diện ví lớn.

## Video hướng dẫn

{% embed url="https://youtu.be/_0CcJeQTcHs" %}

## Chuẩn bị

1. Địa chỉ hợp đồng token cần snapshot (Mint Address).
2. Không cần kết nối ví, cũng không mất phí.

## Các bước thao tác

### 1. Mở trang snapshot và chọn mainnet

Mở trang [Snapshot token](https://sol.gtokentool.com/zh-CN/Token/Snapshot), chọn nút mạng **Main** (mainnet). Tính năng này không cần kết nối ví.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-page.png" alt=""><figcaption><p>Mở trang snapshot token và chọn mainnet</p></figcaption></figure>

### 2. Nhập địa chỉ token

Dán địa chỉ token cần snapshot vào ô "Địa chỉ token". Nhận diện xong, phía dưới sẽ hiện tên và biểu tượng của token, hãy xác nhận đúng là token bạn cần tra.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-token.png" alt=""><figcaption><p>Nhập địa chỉ token để hiện thông tin</p></figcaption></figure>

### 3. Đặt điều kiện lọc rồi nhấp "Snapshot ngay"

Trong mục "Lọc dữ liệu snapshot", đặt phạm vi cần xuất:

* **Thứ hạng nắm giữ**: chọn TOP100, TOP500, TOP1000, TOP2000... hoặc điền số địa chỉ muốn xuất vào ô "Số lượng".
* **Lượng token nắm giữ tối thiểu**: không bắt buộc. Điền vào thì chỉ giữ những địa chỉ có lượng nắm giữ từ mức đó trở lên.

Đặt xong thì nhấp "Snapshot ngay".

### 4. Xem và tải kết quả snapshot

Snapshot xong, có thể xem kết quả ngay trên trang và tải dữ liệu về (file xlsx, tên mặc định là wallets.xlsx) để dùng cho airdrop hoặc phân tích sau này.

<figure><img src="../../.gitbook/assets/image (531).png" alt=""><figcaption><p>Tải dữ liệu snapshot</p></figcaption></figure>

## Kết quả và lưu ý

* Trang báo tải thành công và bạn có file xlsx là snapshot đã xong.
* Dữ liệu snapshot tính theo độ cao khối hoặc thời điểm lúc tạo; thay đổi nắm giữ về sau không phản ánh vào file đã xuất. Cần dữ liệu mới nhất thì snapshot lại.

## Câu hỏi thường gặp

### Q: Công cụ snapshot hỗ trợ những loại token nào?

**A:** Hỗ trợ mọi token theo chuẩn SPL, gồm token chuẩn, Token-2022 và token chia thưởng người nắm giữ.

### Q: Snapshot lọc được những địa chỉ nào?

**A:** Có thể lọc địa chỉ nắm giữ trong Top 100–10000, hoặc đặt số lượng nắm giữ tối thiểu để tự chọn nhóm người dùng mục tiêu.

### Q: Kết quả snapshot có xuất ra được không?

**A:** Được, xuất thành file xlsx, tiện cho chia airdrop hoặc phân tích thị trường.

### Q: Dữ liệu snapshot có chính xác không?

**A:** Dữ liệu snapshot tính theo một độ cao khối hoặc thời điểm nhất định; qua thời điểm đó, dữ liệu nắm giữ có thể đã thay đổi.

### Q: Công cụ snapshot token có mất phí không?

**A:** Không mất phí, dùng miễn phí.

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
