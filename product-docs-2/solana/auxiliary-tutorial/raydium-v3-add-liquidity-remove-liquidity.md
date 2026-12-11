---
description: Hướng dẫn thêm và rút pool trên giao diện chính thức Raydium chuẩn/CPMM, kèm đối chiếu CreatePool của GTokenTool.
---

# Thêm / rút thanh khoản Raydium V3

「Raydium V3」trong tài liệu cộng đồng thường chỉ đường **pool chuẩn không cần tự tạo OpenBook, phí thấp hơn (CPMM...)**, tương ứng với lựa chọn **CPMM** (và CLMM...) của CreatePool trên GTokenTool. Nhãn nút cụ thể lấy theo giao diện hiện tại của trang Raydium.

## Video hướng dẫn

{% embed url="https://youtu.be/AEkgk44asBI" %}

## Chuẩn bị

1. Ví Solana; xử lý quyền đóng băng/quyền mint của token theo yêu cầu của Raydium (thường phải từ bỏ quyền đóng băng).
2. Chừa sẵn phí tạo pool (CPMM chính thức thường khoảng **0.2 SOL**) và phí mạng; GTokenTool thu thêm phí nền tảng **0.08 SOL / pool**.
3. Cần biết: một số công cụ sniper/bảng giá bên thứ ba hỗ trợ CPMM/CLMM chưa đầy đủ.

## Các bước thao tác

### Khuyến nghị: GTokenTool

1. Mở [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Chọn **CPMM** (tích hằng chuẩn) hoặc **CLMM**.
3. Điền cặp token cùng số lượng/giá → ký. Chi tiết xem [Hướng dẫn Raydium CPMM](../liquidity-management/raydium-cpmm-create-liquidity.md), [Hướng dẫn CLMM](../liquidity-management/raydium-clmm-create-liquidity.md).

### Thêm pool trên giao diện chính thức (phụ trợ)

1. Mở [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) (hoặc lối thanh khoản trong điều hướng trang chính thức), kết nối ví. Có thể nhấp phần cài đặt ở góc phải trên để đổi ngôn ngữ:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. Chọn tạo → AMM chuẩn / CPMM (thanh khoản tập trung thì chọn CLMM, thao tác phức tạp hơn).

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Điền số lượng token, số lượng báo giá, thời điểm mở bán và giá khởi điểm → khởi tạo và xác nhận trong ví.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

Về thời điểm mở bán, Raydium thường hiển thị đối chiếu giữa UTC và múi giờ địa phương:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. Lưu thông tin pool trong thông báo thành công.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### Rút thanh khoản

* Trên giao diện chính thức: vào Portfolio / vị thế của tôi, tìm pool chuẩn và rút theo tỷ lệ.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* Hoặc dùng [Rút thanh khoản](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) của GTokenTool.

Nếu đã đặt thời điểm mở bán trong tương lai thì trước giờ mở bán có thể chưa thấy vị thế.

## Câu hỏi thường gặp

### Q: V3/CPMM có gì hơn V2 cũ?

**A:** Thường không phải tự tạo Market ID, chi phí tạo pool thấp hơn, hỗ trợ Token-2022 dễ hơn. Nhược điểm là một số công cụ cũ có thể chưa thích ứng.

### Q: Chưa đóng quyền đóng băng thì sao?

**A:** Vào [Quản lý token](https://sol.gtokentool.com/zh-CN/Token/management) từ bỏ quyền đóng băng rồi thử lại; vẫn lỗi thì xóa cache hoặc đổi mạng rồi thử lại.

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
