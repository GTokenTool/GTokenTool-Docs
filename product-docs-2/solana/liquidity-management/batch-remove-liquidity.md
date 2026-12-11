---
description: "Rút hàng loạt vị thế LP PumpSwap trong ví; phí 0.001 SOL cho mỗi vị thế được chọn."
---

# Hướng dẫn rút thanh khoản hàng loạt Solana

Công cụ **rút thanh khoản hàng loạt** của GTokenTool quét các vị thế LP **PumpSwap** trong ví hiện tại và cho phép chọn nhiều vị thế để rút một lần. Phần đã khóa sẽ không bị rút hàng loạt, phải đợi hết hạn rồi xử lý ở trang quản lý khóa.

Phí dịch vụ nền tảng là **0.001 SOL cho mỗi vị thế được chọn** (tóm tắt trên trang: `Phí dịch vụ 0.001 SOL × N`). Phí mạng trả riêng.

## Chuẩn bị

1. Ví đang giữ LP PumpSwap ([Hướng dẫn cài Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), **Solana Mainnet**.
2. Để dư `0.001 SOL × số vị thế` + phí mạng.
3. Nếu chỉ cần rút một pool không phải PumpSwap, hãy dùng [rút thanh khoản](remove-liquidity.md).

## Các bước thao tác

### 1. Mở trang rút hàng loạt và kết nối ví

Mở trang: [https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="Rút thanh khoản hàng loạt khi chưa có dữ liệu"><figcaption><p>Rút thanh khoản hàng loạt (0 vị thế / phí 0.001 SOL × 0)</p></figcaption></figure>

### 2. Xem tổng quan và danh sách vị thế

Sau khi kết nối, trang liệt kê các vị thế PumpSwap có số dư LP lớn hơn 0, phân biệt rút được / khóa một phần / khóa toàn bộ. LP đang khóa sẽ không được đưa vào rút hàng loạt.

### 3. Tích các vị thế cần rút

Mỗi vị thế tích chọn độc lập. Trang hàng loạt sẽ rút **toàn bộ** LP của các vị thế đã chọn, không rút một phần được; muốn rút một phần hãy dùng trang rút từng pool.

### 4. Xác nhận tóm tắt và ký

Kiểm tra 「Đã chọn」và 「Phí dịch vụ 0.001 SOL × N」rồi bấm thao tác và xác nhận trong ví. Mỗi pool thường là một giao dịch riêng, ví có thể yêu cầu ký liên tiếp.

## Kết quả và lưu ý

* SOL và token rút ra về ví hiện tại.
* LP đang khóa phải đợi hết hạn rồi nhận/xử lý ở [quản lý khóa](https://sol.gtokentool.com/zh-CN/locks/managementLock).

## Câu hỏi thường gặp

### Q: Có thể chỉ chọn một vài vị thế không?

**A:** Được, tích chọn nhiều ô tùy ý.

### Q: Vì sao có nhiều giao dịch?

**A:** Mỗi pool lên chuỗi riêng; trang sẽ gửi lần lượt từng giao dịch.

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
