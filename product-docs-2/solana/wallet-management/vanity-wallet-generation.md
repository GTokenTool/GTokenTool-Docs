---
description: "Tạo cục bộ địa chỉ ví Solana vanity với tiền tố hoặc hậu tố tự chọn, không thu phí dịch vụ."
---

# Tạo ví vanity Solana

Công cụ **tạo địa chỉ vanity** của GTokenTool dò cục bộ để sinh địa chỉ Solana mang tiền tố và/hoặc hậu tố chỉ định. Có thể đặt phân biệt hoa thường và số luồng; phù hợp cho địa chỉ nhận của thương hiệu hoặc địa chỉ dễ nhận diện khi trưng bày.

Phí dịch vụ nền tảng: **không**. Bộ ký tự là Base58 (58 ký tự), **không có** `0`, `O`, `I`, `l`.

## Video hướng dẫn

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## Chuẩn bị

1. Một máy tính (nên dùng trình duyệt trên desktop; số luồng càng cao càng tốn tài nguyên máy).
2. Tùy chọn: ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), để nhập khóa riêng tạo ra về sau.
3. Công cụ này **không cần kết nối ví**. Chỉ cần chọn mạng **Solana Mainnet**.
4. Nên để tiền tố/hậu tố ngắn; càng dài thì thời gian chờ càng tăng theo cấp số nhân.

## Các bước thao tác

### 1. Mở trang tạo vanity

Mở trang: [https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)

Ở góc phải trên, xác nhận đúng ngôn ngữ hiển thị và mạng **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-header.png" alt="Trang tạo địa chỉ vanity"><figcaption><p>Tạo địa chỉ vanity (Base58, 58 ký tự)</p></figcaption></figure>

### 2. Điền tiền tố, hậu tố và các tùy chọn

* **Tiền tố vanity** / **Hậu tố vanity**: điền theo nhu cầu; có thể chỉ điền một, hoặc điền cả hai (khi điền cả hai thì địa chỉ phải khớp cả đầu lẫn cuối).
* **Phân biệt hoa thường**: mặc định 「Không」; cần khớp chính xác hoa thường thì chuyển sang 「Có」.
* **Số luồng**: chọn 1 / 4 / 8 / 16, mặc định 1. Máy đủ khỏe có thể tăng để dò nhanh hơn.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-pattern.png" alt="Tiền tố và hậu tố"><figcaption><p>Điền tiền tố và hậu tố vanity</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-vanity-case-sensitive.png" alt="Bật phân biệt hoa thường"><figcaption><p>Đặt 「Phân biệt hoa thường」thành 「Có」</p></figcaption></figure>

{% hint style="warning" %}
Đừng dùng những ký tự bị Base58 loại: `0`, `O`, `I`, `l`. Số ký tự tự đặt quá dài có thể rất lâu vẫn không khớp.
{% endhint %}

### 3. Tạo và lưu khóa riêng

Bấm 「Tạo」, trang hiển thị số lượng đã tạo, tốc độ, độ khó và thời gian dự kiến. Khi khớp, **lưu khóa riêng ngay**, rồi nhập vào Phantom hoặc ví khác. Cần dừng thì bấm 「Dừng」.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-generate.png" alt="Tạo và dừng"><figcaption><p>Số luồng và nút 「Tạo / Dừng」</p></figcaption></figure>

{% hint style="danger" %}
Khóa riêng chính là quyền kiểm soát tài sản. Hãy sao lưu ngoại tuyến, đừng chụp màn hình gửi vào ứng dụng chat; mất là không lấy lại được. Địa chỉ vanity càng nổi bật càng phải giữ kín.
{% endhint %}

## Kết quả và lưu ý

* Xuất hiện địa chỉ đích và khóa riêng tức là đã tạo thành công.
* Phí dịch vụ: không; các thao tác on-chain sau khi nhập ví vẫn cần tự có SOL.
* Nền tảng bảo mật giống ví thường, nhưng địa chỉ vanity dễ thành mục tiêu lừa đảo và tấn công xã hội hơn.

## Câu hỏi thường gặp

### Q: Ví vanity có an toàn như ví thường không?

**A:** Thuật toán mã hóa giống nhau. Ví vanity nổi bật hơn nên càng phải giữ khóa riêng cẩn thận.

### Q: Có mất phí không?

**A:** Tạo cục bộ tại GTokenTool không thu phí dịch vụ. Hãy cảnh giác với chiêu lừa "ra ví vanity trong vài giây".

### Q: Có thể tự đặt ký tự tùy ý không?

**A:** Không. Phải đúng bảng Base58 và không dùng `0`, `O`, `I`, `l`.

### Q: Mất khóa riêng có tìm lại được không?

**A:** Không. Không có dịch vụ tập trung nào giữ khóa riêng của bạn, mất là mất vĩnh viễn.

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
