---
description: Cũng là công cụ “Mua bằng địa chỉ mới”; tắt “mua xong chuyển về ví chính”để token ở lại địa chỉ mới, tăng số địa chỉ nắm giữ.
---

# Mua địa chỉ mới Pump (↑Holders)

Trang này hướng dẫn cách dùng khi **tắt** “mua xong chuyển về ví chính”: token mua được giữ lại ở địa chỉ mới, vừa tăng mức sôi động giao dịch và số lần mua từ địa chỉ độc lập, vừa tăng số địa chỉ nắm giữ. Cách dùng khi bật thu gom (mặc định BẬT) xem bài Mua địa chỉ mới Pump (↑Makers). Có thể mở [Mua bằng địa chỉ mới](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers). Phí ở cuối trang hiển thị **0.001 SOL**; hướng dẫn ghi phí dịch vụ **0.001 SOL / ví mới**.

## Chuẩn bị

1. Máy tính hoặc điện thoại đã cài ví Solana ([Hướng dẫn cài ví Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. Private key của ví vốn (chỉ điền trên trang chính thức).
3. Địa chỉ hợp đồng của token cần mua.
4. Ví vốn phải để đủ khoản dự phòng nạp, tiền mua, tip, phí dịch vụ và phí mạng; khi tắt thu gom, hệ thống còn giữ lại một ít SOL ở địa chỉ mới.
5. **Phí**: phí **0.001 SOL**; hướng dẫn ghi “phí dịch vụ 0.001 SOL / ví mới”. Các mức tip ưu tiên **0.0001 / 0.0003 / 0.0008** SOL.

## Các bước thao tác

### 1. Mở trang mua bằng địa chỉ mới

Mở: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

Tiêu đề trang là “Mua bằng địa chỉ mới”. Chỉ cần tắt “mua xong chuyển về ví chính”là vào đúng trạng thái mà trang này mô tả.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="Toàn trang mua bằng địa chỉ mới (thu gom đang tắt)"><figcaption><p>Ở đây “mua xong chuyển về ví chính”đã tắt, token sẽ ở lại địa chỉ mới</p></figcaption></figure>

### 2. Chọn token cần mua và DEX

Trong “01 Token cần mua”, điền địa chỉ token; ô chọn DEX mặc định là **Pump**. Các ô này không thay đổi theo công tắc thu gom.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="Token cần mua và DEX"><figcaption><p>Điền token cần mua; ô chọn DEX hiển thị Pump</p></figcaption></figure>

### 3. Điền ví vốn

Trong “02 Ví”, điền “Private key”, có thể dùng “Làm mới số dư”để đối chiếu.

{% hint style="warning" %}
Chỉ điền private key ở trang chính thức. Tắt thu gom thì địa chỉ mới sẽ giữ token và SOL dự phòng, càng phải bảo quản kỹ bảng có thể được tải về ở lần nhấp “Bắt đầu”đầu tiên.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="Ô ví vốn đang trống"><figcaption><p>Khu nhập private key của ví vốn; trạng thái trống thì địa chỉ và số dư là --</p></figcaption></figure>

### 4. Tắt thu gom và đặt tham số

Trong “03 Tham số mua”, đặt số địa chỉ mua, số tiền mua và chuyển “mua xong chuyển về ví chính”sang **tắt**. Khi tắt, phần giải thích ghi: token mua được sẽ ở lại địa chỉ mới, vừa tăng mức sôi động giao dịch và số lần mua từ địa chỉ độc lập, vừa tăng số địa chỉ nắm giữ; hệ thống giữ lại một ít SOL để dùng cho giao dịch hoặc thu gom về sau. Sau đó chọn mức tip ưu tiên.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="Tham số mua khi tắt thu gom"><figcaption><p>“Mua xong chuyển về ví chính”đã tắt; đối chiếu số tiền mua và tip ưu tiên</p></figcaption></figure>

### 5. Dùng “Bắt đầu”để tạo ví và xác nhận giao dịch

Bản đang chạy **không có** nút “Tạo ví”. Nút tương đương là “Bắt đầu”khi chưa bấm. Ghi chú bên cạnh: lần nhấp đầu tạo ví mới và tải bảng về, nhấp lần hai xác nhận mới bắt đầu giao dịch. Phí **0.001 SOL**.

FAQ trong trang còn ghi: private key của ví mới có được lưu không?/Không. Ví mới được tạo ngay trên trang, log chỉ hiện địa chỉ và mã giao dịch, không xuất file private key. Còn ghi chú cạnh nút lại nói lần nhấp đầu sẽ tải bảng về.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="Nút bắt đầu chưa bấm và ghi chú tải bảng"><figcaption><p>Nút “Bắt đầu”chưa bấm cùng ghi chú “lần nhấp đầu tạo ví mới và tải bảng về”; bài này không bấm nút đó</p></figcaption></figure>

## Kết quả và lưu ý

* Khác biệt so với bài Makers chỉ nằm ở công tắc “mua xong chuyển về ví chính”.
* Tắt thu gom sẽ làm tăng số địa chỉ nắm giữ; địa chỉ mới cần giữ một ít SOL cho giao dịch hoặc thu gom về sau.
* FAQ trong trang ghi không xuất file private key, ghi chú cạnh nút lại nói lần nhấp đầu sẽ tải bảng về; hãy tự bảo quản file tải về trên máy.

## Câu hỏi thường gặp

### Q: Khác gì so với bài Makers?

**A:** Chỉ khác công tắc thu gom: Makers mặc định bật (token về ví chính); trang này tắt (token ở lại địa chỉ mới). Phí, DEX và logic nút bắt đầu giống nhau. Chi tiết xem bài Makers.

### Q: Có nút “Tạo ví”không?

**A:** Không. Hãy dùng “Bắt đầu”: lần đầu tạo và tải bảng về, lần hai xác nhận mới giao dịch.

### Q: Rốt cuộc private key có bị xuất ra không?

**A:** FAQ ghi không xuất file private key; ghi chú cạnh nút ghi lần nhấp đầu sẽ tải bảng về. Hãy tự bảo quản file tải về trên máy.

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
