---
description: "Đốt LP hoặc NFT vị thế của pool Raydium / PumpSwap / Meteora…, từ bỏ vĩnh viễn quyền rút pool; phí 0.01 SOL."
---

# Hướng dẫn đốt thanh khoản Solana

Công cụ **đốt thanh khoản** của GTokenTool dùng để hủy LP token hoặc NFT vị thế trong các pool được hỗ trợ, từ bỏ vĩnh viễn quyền với phần thanh khoản tương ứng. Dự trữ của pool vẫn nằm trong pool để giao dịch, nhưng phần đã đốt thì về sau không rút ra được nữa.

Phí dịch vụ nền tảng là **0.01 SOL** (trên trang ghi: `Phí 0.01 SOL`). Cộng thêm phí mạng Solana.

Loại pool được hỗ trợ: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), trong ví có LP / vị thế cần đốt.
2. Để dư **0.01 SOL** phí dịch vụ + phí mạng.
3. Nhớ **loại pool** và **token định giá** (SOL / USDT / USDC) đã dùng khi thêm pool.
4. Chắc chắn bạn thật sự muốn từ bỏ vĩnh viễn quyền rút pool — thao tác không thể hoàn tác.

## Các bước thao tác

### 1. Mở trang đốt thanh khoản và kết nối ví

Mở trang: [https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)

Xác nhận đúng ngôn ngữ hiển thị và mạng **Solana Mainnet**, bấm “Connect”.

<figure><img src="../../.gitbook/assets/en-solliq-burn-liquidity.png" alt="Biểu mẫu đốt thanh khoản khi chưa có dữ liệu"><figcaption><p>Đốt thanh khoản (chưa kết nối / phí 0.01 SOL)</p></figcaption></figure>

### 2. Điền token, chọn token định giá và loại pool

* Nhập **hợp đồng token** (cũng có thể nhập địa chỉ LP hoặc địa chỉ pool, trang tự nhận diện).
* Chọn token định giá: **SOL / USDT / USDC**.
* Chọn loại pool: **V4 / CP / CL / PS / D2** (phải giống lúc thêm pool).

### 3. Kiểm tra chi tiết vị thế

Khớp thành công sẽ hiển thị ID pool, thông tin LP và số dư của bạn. Nếu báo không có vị thế, hãy kiểm tra xem đã chọn sai loại pool hoặc token định giá chưa.

### 4. Đặt số lượng đốt và xác nhận

* AMM V4 / CPMM / PumpSwap: nhập lượng LP không vượt số dư, hoặc dùng nút nhanh **25% / 50% / 75% / 100%**.
* CLMM / DAMM V2: vị thế là NFT, đốt theo **cả vị thế**, không có ô nhập số lượng riêng.

Xác nhận phí **0.01 SOL** rồi gửi và ký trong ví.

{% hint style="danger" %}
Đốt không thể hoàn tác: khi LP đã bị hủy hoặc NFT vị thế đã chuyển vào địa chỉ đốt, phần thanh khoản tương ứng không lấy lại được nữa, cũng không còn hưởng phí giao dịch.
{% endhint %}

## Kết quả và lưu ý

* Đốt khác với rút pool: dự trữ vẫn nằm trong pool, đường giá thị trường không đổi; thứ biến mất là quyền LP của bạn.
* Nếu chỉ muốn lấy lại token, hãy dùng [rút thanh khoản](remove-liquidity.md), đừng đốt.

## Câu hỏi thường gặp

### Q: Đốt và rút khác nhau thế nào?

**A:** Rút sẽ trả SOL/token về ví theo tỷ lệ; đốt hủy quyền LP và không hoàn vốn, dùng để chứng minh thanh khoản "không rút đi được".

### Q: Có thể chỉ đốt một phần không?

**A:** Với pool LP thay thế được thì có; CLMM / DAMM V2 chỉ đốt cả vị thế.

### Q: Phí bao nhiêu?

**A:** Mỗi lần **0.01 SOL** phí dịch vụ + phí mạng.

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
