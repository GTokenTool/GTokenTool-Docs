---
description: >-
  Tích hợp API Bundle Binance/BSC của GTokenTool—tương tự Jito trên Solana,
  chống MEV bằng tip, 0.001 BNB mỗi hash.
icon: book
---

# Hướng dẫn tích hợp dịch vụ Bundle Binance

GTokenTool cung cấp dịch vụ tương tự Jito trên Solana. Chỉ cần thêm tip là có thể bundle giao dịch và hỗ trợ chống bot sandwich. Mỗi hash chỉ tốn 0.001 BNB. Dưới đây là hướng dẫn sử dụng cụ thể.

## Tham số yêu cầu

Chúng tôi đã đơn giản hóa payload. Gửi giao dịch bundle chỉ cần hai tham số—rất đơn giản và nhanh.

`txs` có thể chứa tối đa 50 metadata giao dịch.

`maxBlockNumber` tối đa là 100 block sau block hiện tại, và không được nhỏ hơn block hiện tại.

Địa chỉ request: https://bundle.gtokentool.com/sendBundleWithoutKey

| Tham số        | Bắt buộc | Định dạng | Ví dụ                     | Ghi chú                                                                                                                                                                      |
| -------------- | -------- | --------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| txs            | Có       | string\[] | \["SIGNED\_RAW\_TX\_HEX"] | Metadata của raw tx đã ký Lưu ý: raw tx đầu tiên phải chuyển đến địa chỉ của chúng tôi. Giá 0.001 BNB mỗi giao dịch. Địa chỉ phí: 0x3Dc20503e9E423201685AeE8687c94b6C4f8D846 |
| maxBlockNumber | Có       | uint64    | 39177941                  | Số block tối đa mà bundle này còn hiệu lực                                                                                                                                   |

### Ví dụ request <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
{
  "txs": ["SIGNED_RAW_TX_HEX"],
  "maxBlockNumber": 39177941
}
```

Gửi JSON này tới endpoint ở trên với `Content-Type: application/json`.

### Ví dụ phản hồi <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**Thành công**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**Lỗi**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low"}}
```

1.Câu hỏi thường gặp: báo `nonce too low`

Nguyên nhân: Khi một địa chỉ dùng nhiều dịch vụ binding cùng lúc (ví dụ approve + mua), mỗi giao dịch cần nonce khác nhau.

### 🤝 Kết nối GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Cộng đồng Telegram**: [Tham gia nhóm chính thức](https://t.me/gtokentool)
* **🐦 Twitter (X)**: [Theo dõi cập nhật](https://x.com/gtokentool)
* **📚 Tài liệu chính thức**: [Xem tài liệu GitBook](https://docs.gtokentool.com/vi)
* **💻 Mã nguồn mở**: [Kho GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Video hướng dẫn**: [Đăng ký YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Cảnh báo rủi ro và miễn trừ trách nhiệm
>
> GTokenTool có quyền sửa đổi, thay đổi hoặc hủy thông báo này bất kỳ lúc nào theo toàn quyền quyết định, vì bất kỳ lý do nào, mà không cần thông báo trước.
>
> Thông tin trên chỉ mang tính tham khảo. GTokenTool không khuyến nghị hay bảo đảm bất kỳ tài sản ảo, sản phẩm hay khuyến mãi nào trên nền tảng. Giá tài sản ảo biến động mạnh và giao dịch có rủi ro lớn. **Hãy đầu tư thận trọng.**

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
