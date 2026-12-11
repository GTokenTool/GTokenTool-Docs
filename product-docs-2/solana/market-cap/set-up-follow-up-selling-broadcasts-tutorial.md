---
description: Gửi kết quả chạy của bot bán theo dõi về nhóm Telegram.
---

# Cài cảnh báo bán theo dõi

Bot bán theo dõi có thể gửi các lệnh mua bắt được và kết quả bán về nhóm Telegram bạn chỉ định. Để dùng tính năng này, trước tiên cần lấy ID nhóm, thêm bot thông báo vào nhóm, rồi quay lại trang bán theo dõi để điền ID nhóm.

## Chuẩn bị

1. Một tài khoản Telegram đang dùng được, cùng một nhóm để nhận thông báo (nên dùng nhóm test trước).
2. ID nhóm. Có thể lấy bằng bot, cách làm ở các bước bên dưới. ID của supergroup thường bắt đầu bằng `-100`.
3. Trang bot bán theo dõi đã mở sẵn để điền 「ID nhóm」. Cách cài xem [Bot bán theo dõi Solana](solana-follow-up-robot-tutorial.md).

## Các bước thao tác

### 1. Lấy ID nhóm Telegram

Mời <mark style="color:purple;">@raw\_data\_bot</mark> vào nhóm rồi gửi `/start`. Bot sẽ trả về toàn bộ thông tin của nhóm, trong đó có ID nhóm. Ghi lại ID nhóm này để điền vào trang bán theo dõi.

Ví dụ (các con số chỉ là mẫu, hãy thay bằng ID nhóm của bạn):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` chính là ID nhóm cần điền. Nếu là supergroup, ID nhóm thường bắt đầu bằng `-100`.

### 2. Mời bot thông báo bán theo dõi

Trong cùng nhóm đó, mời <mark style="color:purple;">@hdjfnmdbot</mark>. Sau khi mời xong, vẫn cần bật thông báo và điền ID nhóm trên trang bán theo dõi thì mới có thông báo.

### 3. Điền ID nhóm trên trang bán theo dõi

Mở trang bot bán theo dõi: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Tìm mục 「Thông báo và hạ tầng」 ngay dưới 「Quy tắc bán」. Đây là phần tùy chọn, để trống vẫn theo dõi bình thường. Trang bán theo dõi mặc định bật 「Thông báo Telegram」. Điền ID nhóm đã sao chép ở bước trên vào ô 「ID nhóm」, gợi ý trong ô là 「Nhập ID nhóm Telegram của bạn」.

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Thông báo Telegram và ID nhóm trong phần Thông báo và hạ tầng"><figcaption><p>Điền ID nhóm Telegram của bạn vào ô 「ID nhóm」</p></figcaption></figure>

Sau khi điền, khởi động theo dõi và giữ trang luôn mở. Nếu cấu hình đúng, nhóm sẽ nhận được tin nhắn liên quan đến lệnh bán. Ảnh dưới là mẫu định dạng thông báo cũ, chỉ để đối chiếu cấu trúc tin nhắn, không phải kết quả của lần thao tác này.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Mẫu tin nhắn bán trên Telegram"><figcaption><p>Mẫu định dạng thông báo Telegram (không phải kết quả lần này)</p></figcaption></figure>

## Kết quả và lưu ý

* Điền sai ID nhóm, không mời <mark style="color:purple;">@hdjfnmdbot</mark>, hoặc không bật 「Thông báo Telegram」 đều có thể khiến bạn không nhận được tin nhắn.
* 「Thông báo và hạ tầng」là phần tùy chọn: không điền ID nhóm vẫn theo dõi bình thường, chỉ là không gửi thông báo về Telegram.
* Trong lúc bán theo dõi chạy, hãy giữ trang luôn mở, nếu không việc theo dõi và thông báo có thể bị ngắt.
* Đừng đăng ID cá nhân hay ID nhóm thật ở nơi công khai.

## Câu hỏi thường gặp

### Q: Sao vẫn không nhận được thông báo?

**A:** Hãy kiểm tra lần lượt: đã mời <mark style="color:purple;">@hdjfnmdbot</mark> vào nhóm chưa; trang bán theo dõi đã bật 「Thông báo Telegram」 và điền đúng ID nhóm chưa; theo dõi đã khởi động và trang vẫn đang mở chưa.

### Q: Không điền ID nhóm thì có bán theo dõi được không?

**A:** Được. Trang ghi rõ 「Cài đặt tùy chọn, để trống vẫn theo dõi bình thường」. ID nhóm chỉ ảnh hưởng đến việc có gửi thông báo về Telegram hay không.

### Q: Điền ID nhóm ở đâu trên trang bán theo dõi?

**A:** Trên trang tương ứng trong [Bot bán theo dõi Solana](solana-follow-up-robot-tutorial.md), mở 「Thông báo và hạ tầng」, dùng 「Thông báo Telegram」và 「ID nhóm」.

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
