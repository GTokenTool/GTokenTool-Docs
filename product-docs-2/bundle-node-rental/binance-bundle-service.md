---
description: Gọi endpoint bundle Binance của GTokenTool với txs và maxBlockNumber.
icon: book
---

# Hướng dẫn tích hợp Binance Bundle

GTokenTool cung cấp dịch vụ bundle tương tự Jito trên Solana. Thêm tip, gửi nhiều giao dịch trong một bundle và giảm rủi ro sandwich bot. Mỗi hash mất 0.001 BNB.

## Chuẩn bị

1. Ví ký được raw transaction trên BNB Chain.
2. Đủ BNB cho tip (0.001 BNB mỗi giao dịch trong bundle) cộng gas.
3. Địa chỉ phí: `0x3Dc20503e9E423201685AeE8687c94b6C4f8D846`.

## Tham số

Endpoint: https://bundle.gtokentool.com/sendBundleWithoutKey

| Tham số        | Bắt buộc | Kiểu      | Ghi chú                                        |
| -------------- | -------- | --------- | ---------------------------------------------- |
| txs            | Có       | \[]string | Raw tx đã ký; cái đầu trả phí (0.001 BNB / tx) |
| maxBlockNumber | Có       | uint64    | Tối đa 100 khối phía trước                     |

## Các bước

1. Ký tip trước.
2. Thêm các raw transaction còn lại (tối đa 50).
3. Đặt maxBlockNumber.
4. POST tới endpoint.

Trang API; không có screenshot UI sản phẩm.

## Kết nối với GTokenTool

* **Cộng đồng Telegram**: [Tham gia nhóm chính thức](https://t.me/gtokentool)
* **Twitter (X)**: [Theo dõi cập nhật](https://x.com/gtokentool)
* **Tài liệu**: [Xem trên GitBook](https://docs.gtokentool.com/vi)
* **Mã nguồn mở**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video hướng dẫn**: [Kênh YouTube](https://www.youtube.com/@GTokenTool)

> **Cảnh báo rủi ro và miễn trừ trách nhiệm**
>
> GTokenTool có quyền sửa, thay đổi hoặc hủy thông báo này bất kỳ lúc nào, vì bất kỳ lý do nào, mà không cần báo trước.
>
> Thông tin trên chỉ mang tính tham khảo. GTokenTool không khuyến nghị hay bảo đảm bất kỳ tài sản ảo, sản phẩm hay chương trình khuyến mãi nào trên nền tảng. Giá tài sản ảo biến động mạnh và giao dịch tiềm ẩn rủi ro lớn. **Hãy đầu tư thận trọng.**
