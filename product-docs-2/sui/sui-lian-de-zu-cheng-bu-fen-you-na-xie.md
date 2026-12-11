---
description: "Các thành phần của chuỗi Sui: blockchain, token, đồng thuận và mạng."
---

# Chuỗi Sui gồm những thành phần nào

Sui đọc là `swē`, bắt nguồn từ từ chỉ nguyên tố nước trong tiếng Nhật, ảnh hưởng này thể hiện ở tên blockchain, token (SUI và MIST) cũng như bộ nhận diện thương hiệu. Bài này giới thiệu vài thành phần cốt lõi của nền tảng Sui, giúp người mới nhanh chóng nắm được bức tranh tổng thể.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Nội dung chính

Trong tài liệu này, khi nói Sui là nói tới toàn bộ các phần tạo nên hệ thống blockchain đó: bản thân blockchain, các mạng khác nhau (ví dụ Mainnet), hoạt động on-chain (giao dịch và object), các thực thể phân tán xác thực hoạt động (validator) và các full node thực thi giao dịch.

### Blockchain Sui

Sui là blockchain Layer 1, trên mạng riêng của mình dùng token gốc SUI để xác thực tính nhất quán của giao dịch. Ethereum (ETH) và Bitcoin (BTC) cũng là Layer 1; những chuỗi phụ thuộc hạ tầng Layer 1 như Polygon (MATIC) thuộc Layer 2.

### Token SUI

Token gốc của Sui là SUI. Giao dịch on-chain thường chỉ liên quan một phần rất nhỏ SUI, để dễ tính toán Sui cung cấp MIST: **1 SUI = 100,000,000 MIST**. Xử lý và lưu trữ giao dịch cần trả Gas, thanh toán bằng SUI (hoặc MIST).

### Đồng thuận Delegated Proof of Stake

Sui dùng cơ chế đồng thuận ủy quyền chứng cứ cổ phần (DPoS) để xác thực giao dịch. Validator phải nắm giữ một lượng SUI nhất định trên mainnet (vốn tự có hoặc hợp tác với Sui Foundation) để chứng minh trách nhiệm với an ninh mạng, đồng thời tránh tiêu tốn năng lượng lớn như các blockchain thời kỳ đầu.

### Các mạng của Sui

Sui có nhiều mạng với mục đích khác nhau:

* **Mainnet:** mạng xử lý giao dịch thật, giao dịch và tài sản thật đều diễn ra trên mainnet.
* **Testnet:** mạng theo giai đoạn, dùng để kiểm thử chất lượng, nơi nhà phát triển thử code trước khi chính thức phát hành.
* **Devnet:** mạng phát triển kém ổn định hơn, dùng để thử nghiệm các tính năng mới nhất.
* **Localnet:** chạy mạng Sui trên máy cục bộ, phù hợp phát triển và gỡ lỗi trong môi trường có kiểm soát.

## Tóm tắt

* Sui là blockchain công khai Layer 1, token gốc là SUI, đơn vị nhỏ nhất là MIST (1 SUI = 100 triệu MIST).
* Thao tác on-chain cần trả Gas, thử nghiệm hãy dùng Testnet / Devnet, tài sản thật chỉ ở Mainnet.
* Phát hành token, chuyển khoản hàng loạt và các thao tác thực tế xem hướng dẫn tương ứng, trang này chỉ giải thích khái niệm.

## Câu hỏi thường gặp

### Q: SUI và MIST quan hệ thế nào?

**A:** MIST là đơn vị nhỏ nhất của SUI, 1 SUI bằng 100,000,000 MIST.

### Q: SUI trên testnet có giá trị không?

**A:** Không. SUI của Testnet / Devnet chỉ dùng để test, không dùng được trên mainnet.

### Q: Người mới nên dùng mạng nào?

**A:** Thao tác thật dùng Mainnet; học và thử dùng Testnet hoặc Devnet để tránh thao tác nhầm trên mainnet.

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
