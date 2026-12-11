---
description: Gửi cảnh báo đóng băng tự động về nhóm Telegram.
---

# Cài cảnh báo đóng băng tự động

Đóng băng tự động có thể gửi các trường hợp phát hiện được về nhóm Telegram bạn chỉ định, để bạn xác nhận rồi mới xử lý, hoặc dùng song song với đóng băng tự động. Để dùng tính năng này, trước tiên cần lấy ID nhóm, thêm bot thông báo vào nhóm, rồi quay lại trang đóng băng tự động để bật thông báo và điền ID nhóm.

## Chuẩn bị

1. Một tài khoản Telegram đang dùng được, cùng một nhóm để nhận cảnh báo (nên dùng nhóm test trước).
2. ID nhóm. Có thể lấy bằng bot, cách làm ở các bước bên dưới. ID của supergroup thường bắt đầu bằng `-100`.
3. Trang đóng băng tự động đã mở sẵn để điền 「ID nhóm」. Cách cài xem [Đóng băng tự động Solana](solana-auto-freeze-tutorial.md).

## Các bước thao tác

### 1. Lấy ID nhóm Telegram

Mời <mark style="color:purple;">@raw\_data\_bot</mark> vào nhóm rồi gửi `/start`. Bot sẽ trả về toàn bộ thông tin của nhóm, trong đó có ID nhóm. Ghi lại ID nhóm này để điền vào trang đóng băng tự động.

Ví dụ (các con số chỉ là mẫu, hãy thay bằng ID nhóm của bạn):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` chính là ID nhóm cần điền. Nếu là supergroup, ID nhóm thường bắt đầu bằng `-100`.

### 2. Mời bot thông báo đóng băng tự động

Trong cùng nhóm đó, mời <mark style="color:purple;">@OfflineTxBot</mark>. Sau khi mời xong, vẫn cần bật 「Thông báo Telegram」và điền ID nhóm trên trang đóng băng tự động thì mới có cảnh báo.

### 3. Bật thông báo và điền ID nhóm trên trang đóng băng tự động

Mở trang đóng băng tự động: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Trong 「Cài đặt theo dõi」, mở 「Cài đặt nâng cao」 (không bắt buộc, mặc định thu gọn). 「Thông báo Telegram」ở trang này mặc định tắt, cần bật thủ công, sau đó điền ID nhóm đã sao chép ở bước trên vào ô 「ID nhóm」, gợi ý trong ô là 「Nhập ID nhóm Telegram của bạn」.

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Bật thông báo Telegram và điền ID nhóm"><figcaption><p>Trang đóng băng tự động mặc định tắt thông báo Telegram, bật lên rồi điền 「ID nhóm」</p></figcaption></figure>

Đóng băng tự động và cảnh báo Telegram là hai công tắc độc lập: có thể chỉ gửi cảnh báo, chỉ bật đóng băng tự động, hoặc bật cả hai. Sau khi điền, hãy giữ trang luôn mở. Ảnh dưới là mẫu định dạng thông báo cũ, chỉ để đối chiếu cấu trúc tin nhắn, không phải kết quả của lần thao tác này.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Mẫu cảnh báo đóng băng tự động trên Telegram"><figcaption><p>Mẫu định dạng cảnh báo Telegram (không phải kết quả lần này)</p></figcaption></figure>

## Kết quả và lưu ý

* Điền sai ID nhóm, không mời <mark style="color:purple;">@OfflineTxBot</mark>, hoặc không bật 「Thông báo Telegram」 đều có thể khiến bạn không nhận được tin nhắn.
* Thông báo Telegram trên trang đóng băng tự động mặc định tắt, khác với trang bán theo dõi (mặc định bật), nên phải bật công tắc trước rồi mới điền ID nhóm.
* Trong lúc đóng băng tự động chạy, hãy giữ trang luôn mở, nếu không việc theo dõi và cảnh báo có thể bị ngắt.
* Đừng đăng ID cá nhân hay ID nhóm thật ở nơi công khai.

## Câu hỏi thường gặp

### Q: Sao vẫn không nhận được cảnh báo?

**A:** Hãy kiểm tra lần lượt: đã mời <mark style="color:purple;">@OfflineTxBot</mark> vào nhóm chưa; trang đóng băng tự động đã mở 「Cài đặt nâng cao」, bật 「Thông báo Telegram」và điền đúng ID nhóm chưa; theo dõi đã khởi động và trang vẫn đang mở chưa.

### Q: Không bật đóng băng tự động, chỉ bật thông báo Telegram được không?

**A:** Được. Trang ghi rõ đóng băng tự động và cảnh báo Telegram là hai công tắc độc lập, có thể chỉ gửi cảnh báo, hoặc bật cả hai cùng lúc.

### Q: Điền ID nhóm ở đâu trên trang đóng băng tự động?

**A:** Trên trang tương ứng trong [Đóng băng tự động Solana](solana-auto-freeze-tutorial.md), mở 「Cài đặt nâng cao」, dùng 「Thông báo Telegram」và 「ID nhóm」.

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
