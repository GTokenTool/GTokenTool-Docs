---
description: "14 mạng EVM mà GTokenTool hỗ trợ và những tính năng dùng được qua nhiều chuỗi"
---

# Hỗ trợ đa chuỗi

Trang tạo token và phần lớn công cụ của GTokenTool đi theo bộ chuyển mạng ở đầu trang: dùng trên BNB Chain thế nào thì chuyển sang Ethereum, Base, Arbitrum… vẫn cùng thao tác. Một số ít tính năng chỉ mở trên chuỗi cụ thể được liệt kê riêng dưới đây.

Cách phát hành và từng bước thao tác xem tại [Token chuẩn](../../chuang-jian-dai-bi/standard-token.md).

## Mạng EVM (14 mạng)

Chuyển mạng trong menu ở đầu trang; thêm `?chainId=` vào thanh địa chỉ cũng mở thẳng mạng tương ứng.

| Mạng | chainId | Ghi chú |
| --- | --- | --- |
| BNB Chain (BSC) | 56 | BEP-20, mạng chính cho phát hành và phần lớn công cụ |
| Ethereum | 1 | ERC-20 |
| Base | 8453 | L2 Ethereum của Coinbase |
| Arbitrum One | 42161 | L2 Ethereum |
| Polygon | 137 | Mạng EVM |
| opBNB | 204 | L2 của BNB Chain |
| Core | 1116 | Tương thích EVM |
| X Layer (chuỗi OKB) | 196 | Mạng EVM của OKX |
| Conflux eSpace | 1030 | Không gian tương thích EVM của Conflux |
| ApeChain | 33139 | Mạng EVM |
| Morph | 2818 | Mạng EVM |
| ARC | 5042 | Mạng EVM |
| Robinhood | 4663 | Mạng EVM |
| BNB Chain Testnet | 97 | Testnet, coin không có giá trị thực |

Gas công cộng dùng coin gốc của từng chuỗi; phí triển khai nền tảng khác nhau theo mạng và loại token (token chuẩn: BSC 0.05 BNB, ETH/Base/ARB 0.02 ETH, Core 1 CORE, X Layer 0.2 OKB, Conflux 200 CFX), còn lại lấy theo hiển thị trên trang tạo.

## Những tính năng hỗ trợ đa chuỗi

Đi theo bộ chuyển mạng ở đầu trang, đổi chuỗi là dùng được ngay:

* Phát hành và quản lý token (7 loại token)
* Tạo pool và thanh khoản: thêm/rút thanh khoản V2, tạo thanh khoản và mua
* Công cụ hàng loạt: gửi hàng loạt, nhiều-nhiều, NFT hàng loạt, tăng địa chỉ nắm giữ, kiểm tra số dư hàng loạt, thu gom hàng loạt
* Khóa: khóa token, khóa LP, lịch sử khóa
* Công cụ ví: tạo hàng loạt, ví vanity, tra số dư, chuyển ẩn danh, di chuyển tài sản
* Công cụ on-chain: quản lý quyền, địa chỉ vanity hợp đồng, gọi hàng loạt, inscription, snapshot token, upload ảnh
* Website, IDO, NFT, đào coin, pre-sale

## Tính năng chỉ có trên BNB Chain

* **Pool ổn định V3**: chỉ mạng chính và testnet BNB Chain.
* **Sàn nội bộ và bundle**: tạo FOUR / Flap, mua theo bó và bán một cú nhấp chỉ trên mạng chính BNB Chain.
* **Bot vốn hóa, copy trade**: bot đi theo menu mạng, dùng được trên các chuỗi; **hội viên vốn hóa** chỉ mở được trên BNB Chain, mở xong dùng chung các chuỗi.

Chọn nhầm chuỗi vẫn xem được trang nhưng thao tác bị vô hiệu hoặc nhắc chuyển mạng.

## Câu hỏi thường gặp

### Q: Vì sao có tính năng chuyển sang chuỗi khác lại không dùng được?

**A:** Pool ổn định V3 cùng sàn nội bộ và bundle chỉ mở trên BNB Chain; hội viên vốn hóa phải mở trên BNB Chain. Các tính năng còn lại đi theo bộ chuyển mạng.

### Q: Đổi mạng thì phí có giống nhau không?

**A:** Không. Phí triển khai nền tảng khác nhau theo mạng và loại token, Gas on-chain cũng khác từng chuỗi; lấy theo hiển thị trên trang và trang xác nhận của ví.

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
