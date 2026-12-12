---
description: "Bot vốn hóa: dùng ví hàng loạt của bạn để tạo khối lượng, mua, bán, mua thấp bán cao; hỗ trợ nhiều chuỗi EVM"
---

# Bot vốn hóa

Bot vốn hóa dùng một loạt ví bạn tạo hoặc nhập để mua bán token của mình: khối lượng giao dịch và độ sôi động người giữ đến từ ví bạn kiểm soát, không phải ví thuê. Chiến lược gồm mua, bán, tạo khối lượng, mua thấp bán cao (kèm chống kẹp), chỉnh được khoảng tiền, khoảng cách và trượt giá; mỗi giao dịch ghi vào nhật ký chạy.

## Video hướng dẫn

{% embed url="https://youtu.be/wogKatGN3Ls" %}

Bot chạy trong tab trình duyệt của bạn, không tải lên máy chủ; mạng theo menu đầu trang, mọi chuỗi EVM trang chính hỗ trợ đều dùng được.

## Chuẩn bị

1. Ví trình duyệt: MetaMask hoặc ví EVM bất kỳ để kết nối ví chính. Cách cài xem [Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Ví chạy: tạo một loạt trong “Ví bot”hoặc nhập khóa riêng có sẵn. Khóa riêng chỉ lưu trong trình duyệt máy, có thể đặt cách mở khóa; mỗi ví phải nạp riêng: số tiền mua một lệnh + một ít Gas.
3. Phí: phí dịch vụ mỗi lệnh khác theo chuỗi (BSC 0.0001 BNB/lệnh, Ethereum 0.00003 ETH/lệnh, theo hiển thị trên trang); mở hội viên vốn hóa thì dùng node công cộng nền tảng không thu theo lệnh. **Hội viên chỉ mở được trên BNB Chain**, mở xong chuỗi khác cũng dùng.
4. Token đã có pool: điền địa chỉ hợp đồng, bảng tự liệt kê pool có thể chạy (loại pool, coin định giá, mức phí).

## Các bước thao tác

### 1. Chọn mạng và kết nối ví

Mở [Bot vốn hóa](https://www.gtokentool.com/bot/robot?chainId=56), chọn chuỗi trong menu đầu trang, nhấp “Kết nối ví”góc phải trên, chọn **Injected** (ví tiện ích như MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Chọn Injected khi kết nối ví</p></figcaption></figure>

### 2. Điền địa chỉ token và chọn pool

Trong “1 · Tài sản giao dịch”dán địa chỉ hợp đồng token, bảng tự đọc pool giao dịch được. Node mặc định là node nền tảng (hội viên dùng node công cộng không phí); pool chọn được “tự động theo thanh khoản”hoặc “chỉ định thủ công”.

<figure><img src="../.gitbook/assets/en-bot-target-2026-12.png" alt=""><figcaption><p>Điền địa chỉ token, chọn node và pool</p></figcaption></figure>

### 3. Chọn chiến lược và đặt tham số

Trong “2 · Chiến lược chạy”chọn một chiến lược: mua, bán, tạo khối lượng, mua thấp bán cao hoặc chống kẹp. Sau đó đặt khoảng tiền mỗi lệnh, khoảng cách giữa các lô và trượt giá; “Cài đặt nâng cao”cấu hình giá mục tiêu và phân bổ ví.

<figure><img src="../.gitbook/assets/en-bot-strategy-2026-12.png" alt=""><figcaption><p>Chọn chiến lược, đặt tiền, khoảng cách và trượt giá</p></figcaption></figure>

### 4. Chuẩn bị ví và bắt đầu chạy

Trong “3 · Chạy”nhấp “Quản lý ví”, tạo hoặc nhập ví chạy; trước hết “Chuẩn bị ví”(bổ sung Gas và tiền mua cho từng ví), rồi nhấp “Ủy quyền trước”.

Cách thực thi chọn “An toàn”hoặc “Nhanh”, đặt số ví mỗi vòng. Lần đầu nên 1 ví mỗi vòng, chạy lượng nhỏ, xác nhận nhật ký khớp lệnh và lý do thất bại bình thường rồi mới tăng.

<figure><img src="../.gitbook/assets/en-bot-wallets-2026-12.png" alt=""><figcaption><p>Ví bot: tạo hoặc nhập ví hàng loạt</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bot-run-2026-12.png" alt=""><figcaption><p>Đặt cách thực thi, số ví mỗi vòng và bắt đầu chạy</p></figcaption></figure>

### 5. Xem nhật ký và dừng

Nhật ký hiển thị theo vòng, theo lệnh; mã giao dịch nhấp xem được trên trình duyệt khối. Chuyển trang không dừng bot, đóng hoặc làm mới trang mới dừng; dừng xong thu gom token và coin gốc về một địa chỉ trên cùng trang.

## Kết quả và lưu ý

* Hao hụt cố định mỗi vòng “mua + bán”: thuế mua + thuế bán + phí pool × 2 + tác động giá × 2 + Gas × 2. Pool không thuế khoảng 0.6%–1%; token thuế 5%/5% một vòng khứ hồi đã hơn 10%.
* Chạy quá nhanh dễ bị sandwich (kẹp giá); nên 1 ví mỗi vòng và giãn khoảng cách.
* Khóa riêng chỉ trong trình duyệt máy; file xuất tự giữ cẩn thận, ai có nó là lấy được coin bên trong.
* Bot chạy theo tab; đóng hoặc làm mới trang sẽ dừng tác vụ đang chạy.
* Hội viên vốn hóa chỉ mở trên BNB Chain; mở xong bot trên chuỗi khác cũng dùng node công cộng, không thu theo lệnh.

## Câu hỏi thường gặp

### Q: Có nhất thiết mở hội viên không?

**A:** Không mở vẫn chạy, nhưng hạn mức thấp hơn, phí mỗi lệnh cao hơn; mở hội viên dùng node công cộng không thu theo lệnh. Hội viên chỉ mở trên BNB Chain, mở xong dùng chung các chuỗi.

### Q: Khóa riêng ví lưu ở đâu?

**A:** Ví tạo lưu trong trình duyệt của bạn, làm mới không mất, xuất được bất cứ lúc nào; có thể đặt cách mở khóa mã hóa.

### Q: Hỗ trợ những chuỗi nào?

**A:** Theo menu mạng đầu trang, mọi chuỗi EVM trang chính hỗ trợ (BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, Core, X Layer, Conflux eSpace, ApeChain, Morph, ARC, Robinhood…).

### Q: Vì sao bị kẹp giá?

**A:** Sandwich là người khác thấy lệnh mua của bạn rồi chèn một lệnh trước và một lệnh sau ăn chênh lệch. Có thể chọn chiến lược “chống kẹp”, giãn khoảng cách, giảm số ví mỗi vòng.

### Q: Tạo khối lượng tốn bao nhiêu?

**A:** Hao hụt cố định mỗi vòng mua bán xem mục “Kết quả và lưu ý”; mục tiêu là giảm lỗ cố định xuống thấp nhất, không phải kiếm lời.

