---
description: "Rút thanh khoản khỏi pool trực tiếp Raydium / PumpSwap / Meteora…, phí 0.005 SOL / lần."
---

# Hướng dẫn rút thanh khoản Solana

Công cụ **rút thanh khoản** của GTokenTool tìm vị thế trực tiếp của bạn theo 「hợp đồng token + token định giá + loại pool」, sau khi ký sẽ đưa SOL và token tương ứng về ví.

Phí dịch vụ nền tảng là **0.005 SOL / lần** (trên trang ghi: `Phí 0.005 SOL`). Phí mạng trả riêng.

Hỗ trợ: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Chuẩn bị

1. Ví Solana đang giữ vị thế đó ([Hướng dẫn cài Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), mạng **Solana Mainnet**.
2. Để dư **0.005 SOL** + phí mạng.
3. Loại pool và token định giá (SOL / USDT / USDC) đã dùng khi thêm pool.

## Các bước thao tác

### 1. Mở trang rút thanh khoản và kết nối ví

Mở trang: [https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/en-solliq-remove-liquidity.png" alt="Biểu mẫu rút thanh khoản khi chưa có dữ liệu"><figcaption><p>Rút thanh khoản Solana (chưa kết nối / phí 0.005 SOL)</p></figcaption></figure>

### 2. Điền token, token định giá và loại pool

Chọn **V4 / CP / CL / PS / D2** giống lúc thêm pool, rồi nhập hợp đồng token và token định giá. Công cụ chỉ nhận những pool trực tiếp có cùng loại.

### 3. Xem vị thế và đặt số lượng rút

Sau khi hiển thị ID pool, tổng LP và số dư LP của bạn:

* AMM / CPMM / PumpSwap: rút theo **số lượng LP**, dùng nút nhanh 25/50/75/100%.
* CLMM / DAMM V2: rút theo tỷ lệ **0–100%**; 100% sẽ đóng position NFT.

### 4. Ký xác nhận

Xác nhận phí **0.005 SOL** rồi ký. Tài sản rút về ví đang kết nối. Trang không đưa trước con số nhận về chính xác, hãy lấy theo kết quả on-chain.

## Kết quả và lưu ý

* Không tìm thấy vị thế: phần lớn là chọn sai token định giá hoặc loại pool, hoặc vị thế nằm ở DEX khác.
* Muốn từ bỏ vĩnh viễn quyền rút pool, hãy dùng [đốt thanh khoản](burn-liquidity.md).
* Với PumpSwap có nhiều vị thế, có thể dùng [rút hàng loạt](batch-remove-liquidity.md).

## Câu hỏi thường gặp

### Q: Trước khi rút có thấy được nhận lại bao nhiêu không?

**A:** Trang hiển thị thông tin pool và LP; số lượng thực tế tính theo tỷ lệ trong pool tại lúc khớp lệnh.

### Q: Ngoài 0.005 SOL còn phải trả gì?

**A:** Phí mạng Solana và phí ưu tiên, do ví đang kết nối trả.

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
