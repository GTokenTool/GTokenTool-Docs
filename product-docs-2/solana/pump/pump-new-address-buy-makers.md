---
description: Dùng ví vốn tạo hàng loạt địa chỉ mới rồi mua token lần lượt; mặc định bật 「mua xong chuyển về ví chính」.
---

# Mua địa chỉ mới Pump (↑Makers)

「Mua bằng địa chỉ mới」tạo hàng loạt địa chỉ Solana mới, cùng một ví vốn nạp tiền cho từng địa chỉ và mua token. Mỗi ví mua lần lượt, không phải cùng lúc. Khi bật 「mua xong chuyển về ví chính」(mặc định bật), token mua được tự động chuyển về ví chính, chỉ làm tăng mức sôi động giao dịch và số lần mua từ địa chỉ độc lập, không tăng số địa chỉ nắm giữ. Phí ở cuối trang hiển thị **0.001 SOL**; hướng dẫn cùng trang lại ghi phí dịch vụ **0.001 SOL / ví mới**.

## Chuẩn bị

1. Máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. Private key của ví vốn (chỉ điền ở 「02 Ví」trên trang chính thức; đừng gửi cho người khác hay dán vào chat).
3. Địa chỉ hợp đồng của token cần mua.
4. Ví vốn phải để đủ: khoản dự phòng nạp cho từng địa chỉ mới, tiền mua, tip, phí dịch vụ và phí mạng; bật thu gom thì còn cần tiền thuê ATA.
5. **Phí**: cuối biểu mẫu ghi 「phí 0.001 SOL」; hướng dẫn ghi 「phí dịch vụ 0.001 SOL / ví mới」. Các mức tip ưu tiên **mặc định 0.0001** / **nhanh 0.0003** / **cực nhanh 0.0008** SOL, cũng có thể tự nhập.

## Các bước thao tác

### 1. Mở trang mua bằng địa chỉ mới

Mở: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

Tiêu đề trang là 「Mua bằng địa chỉ mới」. Trên thanh trên cùng xác nhận **Solana Mainnet**; khi chưa kết nối sẽ thấy **Connect**. 「Mua xong chuyển về ví chính」mặc định đang bật.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1Ccixdw5hMX4orVoRS6E/pump-makers-01-full.png" alt="Toàn trang mua bằng địa chỉ mới khi chưa kết nối (thu gom đang bật)"><figcaption><p>Toàn trang khi chưa kết nối: token cần mua, ví vốn, tham số mua và tham số thực thi; 「Mua xong chuyển về ví chính」mặc định bật</p></figcaption></figure>

### 2. Chọn token cần mua và DEX

Trong 「01 Token cần mua」, điền token theo gợi ý 「Chọn hoặc nhập địa chỉ token」. Ô chọn DEX mặc định là **Pump** (bài này không đổi ô chọn đó).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/Xg3KnKFY9ZJkZZjoIzR3/pump-makers-02-token-dex.png" alt="Biểu mẫu token cần mua và DEX đang trống"><figcaption><p>Chọn hoặc nhập địa chỉ trong ô token cần mua; ô chọn DEX hiển thị Pump</p></figcaption></figure>

### 3. Điền private key của ví vốn

Trong 「02 Ví」, điền private key của ví vốn vào ô 「Private key」theo gợi ý 「Nhập private key」. Có thể nhấp 「Làm mới số dư」để đối chiếu địa chỉ ví, số dư SOL và số dư TOKEN (trạng thái trống hiển thị --).

{% hint style="warning" %}
Chỉ điền private key ở trang chính thức, đừng gửi cho người khác hay dán vào chat. Điền xong nên làm mới số dư trước rồi mới làm tiếp.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/RW0jSBOJIGEu82kclPK5/pump-makers-03-payer-empty.png" alt="Ô private key của ví vốn đang trống"><figcaption><p>Điền ví vốn vào ô 「Private key」; chưa điền thì địa chỉ và số dư là --</p></figcaption></figure>

### 4. Đặt tham số mua và tip

Trong 「03 Tham số mua」, thiết lập:

* Số địa chỉ mua: dùng mức sẵn có **4 / 40 / 100 / 500 / 1000**, hoặc tự nhập số ví.
* 「Số tiền mua · Ngẫu nhiên」: tắt thì điền một mức 「Số tiền mua」chung (ví dụ mặc định trên site là 0.00001 SOL).
* 「Mua xong chuyển về ví chính」: bài này giữ **bật**. Khi bật, phần giải thích ghi: token mua được tự chuyển về ví chính, chỉ làm tăng mức sôi động giao dịch và số lần mua từ địa chỉ độc lập, không tăng số địa chỉ nắm giữ. Muốn giữ token ở địa chỉ mới để tăng số địa chỉ nắm giữ thì xem bài Mua địa chỉ mới Pump (↑Holders) — cùng công cụ, chỉ tắt công tắc.
* Tip ưu tiên: chọn **mặc định 0.0001** / **nhanh 0.0003** / **cực nhanh 0.0008**, hoặc tự nhập.

### 5. Kiểm tra phí rồi bắt đầu

Trong 「04 Tham số thực thi」, nút chưa bấm là 「Bắt đầu」. Ghi chú dưới nút: lần nhấp đầu tạo ví mới và tải bảng về, nhấp lần hai xác nhận mới bắt đầu giao dịch. Dòng phí hiển thị **0.001 SOL**. Trang này không có nút 「Tạo ví」riêng; thao tác tương đương chính là nút 「Bắt đầu」chưa bấm.

Hướng dẫn cùng trang còn ghi: phí dịch vụ 0.001 SOL / ví mới; kiểm tra trước số dư theo công thức 「số lượng × (0.009 hoặc 0.006 dự phòng nạp + tiền mua + tip + phí dịch vụ + 0.000005), bật thu gom thì cộng thêm tiền thuê ATA」.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/XrN2pcl9Ea4glDyIeKJi/pump-makers-04-params.png" alt="Tham số mua, nút bắt đầu và phí"><figcaption><p>Đặt số địa chỉ mua, số tiền, công tắc thu gom và tip ưu tiên; đối chiếu ghi chú cạnh nút 「Bắt đầu」và phí 0.001 SOL</p></figcaption></figure>

## Kết quả và lưu ý

* Việc mua chạy **lần lượt** theo từng ví mới, không đóng gói cùng một block.
* Khi bật thu gom (mặc định), token quay về ví vốn nên số địa chỉ nắm giữ không tăng vì công cụ này.
* Nhấp 「Bắt đầu」lần đầu sẽ tạo ví mới và tải bảng về; nhấp lần hai xác nhận mới giao dịch. Hãy lưu giữ cẩn thận nội dung đã tải; bài này không đăng ảnh khóa đã tạo hay kết quả đã gửi.
* FAQ trong trang ghi 「không xuất file private key」, còn ghi chú cạnh nút lại nói lần nhấp đầu sẽ tải bảng về. Hãy tự bảo quản mọi file tải về trên máy.

## Câu hỏi thường gặp

### Q: 「Mua xong chuyển về ví chính」bật hay tắt khác nhau thế nào?

**A:** Bật (mặc định trên trang này): token tự chuyển về ví chính, chủ yếu tăng mức sôi động và số lần mua từ địa chỉ độc lập. Tắt: token ở lại địa chỉ mới, có thể tăng số địa chỉ nắm giữ, hệ thống sẽ giữ lại một ít SOL. Các bước ở trạng thái tắt xem bài Holders.

### Q: Phí dịch vụ là bao nhiêu?

**A:** Cuối biểu mẫu ghi phí 0.001 SOL; hướng dẫn ghi phí dịch vụ 0.001 SOL / ví mới. Hãy đảm bảo số dư ví vốn vượt qua bước kiểm tra trước trên trang.

### Q: Vì sao không có nút 「Tạo ví」?

**A:** Bản đang chạy không có nút 「Tạo ví」riêng. Ghi chú cạnh nút 「Bắt đầu」cho biết: lần nhấp đầu tạo ví mới và tải bảng về, nhấp lần hai xác nhận mới bắt đầu giao dịch.

### Q: Private key của ví mới có bị xuất ra không?

**A:** FAQ trong trang ghi: không; ví mới được tạo ngay trên trang, log chỉ hiện địa chỉ và mã giao dịch, không xuất file private key. Còn ghi chú cạnh nút lại nói lần nhấp đầu sẽ tải bảng về. Hãy tự bảo quản mọi file tải về trên máy.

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
