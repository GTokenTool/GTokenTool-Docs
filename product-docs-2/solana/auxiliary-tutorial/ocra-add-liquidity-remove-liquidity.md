---
description: Hướng dẫn phụ trợ tạo và rút thanh khoản trên Orca chính thức hoặc trên GTokenTool.
---

# Tạo / rút thanh khoản Orca

Orca là một trong những DEX lớn trên Solana. Bạn có thể thêm pool trên giao diện chính thức của Orca, hoặc chọn **Orca** trong [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) của GTokenTool.

## Chuẩn bị

1. Ví Solana; chừa sẵn phí nền tảng (GTokenTool **0.08 SOL / pool**) cùng phí tài khoản/phí mạng phía Orca.
2. Số dư token mục tiêu và token báo giá; hiểu ý nghĩa các tham số pool ổn định/thanh khoản tập trung.

## Các bước thao tác

### Khuyến nghị: GTokenTool

1. Mở [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Chọn **Orca**.
3. Điền giá khởi điểm và số lượng nạp theo trang → ký. Chi tiết xem [Hướng dẫn tạo pool Orca](../liquidity-management/orca-create-stable-liquidity.md).

### Giao diện chính thức (phụ trợ)

1. Mở lối thanh khoản/pool tại [https://www.orca.so](https://www.orca.so) (tài liệu cũ thường ghi `orca.so/create-pool`), kết nối ví. Điền thông tin token:

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption></figcaption></figure>

2. Chọn cặp token và loại pool, nhập số lượng hoặc khoảng giá.

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption></figcaption></figure>

3. Xác nhận giao dịch; lưu thông tin vị thế. Có thể xem ở mục thanh khoản / Portfolio:

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption></figcaption></figure>

4. Khi rút, giảm thanh khoản hoặc đóng vị thế ở trang vị thế, lấy xác nhận trong ví làm chuẩn.

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## Câu hỏi thường gặp

### Q: Dùng chung với pool Raydium được không?

**A:** Không. Vị thế ở các DEX khác nhau không dùng chung; khi rút phải chọn đúng nền tảng.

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
