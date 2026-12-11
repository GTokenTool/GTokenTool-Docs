---
description: Gom TON hoặc Jetton từ nhiều ví TON về một địa chỉ.
---

# Hướng dẫn thu gom hàng loạt TON

Công cụ thu gom hàng loạt dùng để chuyển TON hoặc Jetton trong nhiều ví về cùng một địa chỉ nhận: dán cụm từ khôi phục hoặc private key của các ví nguồn, đặt địa chỉ đích và số lượng, công cụ sẽ ký và gửi tại máy lần lượt từng ví. Phù hợp để thu số dư trong ví phụ về ví chính.

Mỗi trang xử lý tối đa **200** ví; mỗi ví thu gom thành công thu **0.02 TON** phí dịch vụ nền tảng, dự phòng phí mạng khoảng **0.001 TON/ví**. Private key chỉ dùng trong bộ nhớ của trang hiện tại để ký tại máy, không tải lên.

## Chuẩn bị

1. Một địa chỉ TON để nhận tài sản.
2. Cụm từ khôi phục hoặc private key của các ví nguồn, mỗi dòng một cái; nên chỉ dùng ví tạm chuyên để thu gom, đừng dán private key ví chính.
3. Mỗi ví nguồn để lại một ít TON trả phí mạng; khi thu gom TON, công cụ tự giữ lại một ít Gas.
4. Thu gom Jetton thì chuẩn bị địa chỉ hợp đồng chính của token; thu gom TON thì để trống.

## Các bước thao tác

### 1. Mở trang thu gom hàng loạt

Mở trang: [https://ton.gtokentool.com/collection](https://ton.gtokentool.com/collection)

Thu gom hàng loạt không cần kết nối ví chính: tài sản đến từ các ví bạn dán bên dưới, địa chỉ đích điền riêng.

<figure><img src="../.gitbook/assets/ton-batch-collect-open-2026-12.png" alt="Cài đặt thu gom"><figcaption><p>Lối vào cài đặt thu gom</p></figcaption></figure>

### 2. Đặt mục tiêu thu gom

* **Địa chỉ hợp đồng token**: để trống là thu gom TON; điền địa chỉ hợp đồng chính của Jetton là thu gom token đó.
* **Thu gom về**: điền địa chỉ nhận tài sản, mọi ví nguồn được chọn đều chuyển về đây.
* **Mỗi ví chuyển bao nhiêu**: để trống nghĩa là thu gom **toàn bộ số dư** của tài sản đó; cũng có thể điền số lượng cố định.
* **Tài sản thu gom**: trang hiển thị đang chọn TON hay một Jetton nào đó, cùng phí dịch vụ dự kiến.

Khi thu gom TON, phí dịch vụ nền tảng và Gas mạng được trừ từ ví nguồn; thu gom toàn bộ thì giao dịch cuối sẽ lấy nốt số dư còn lại, nên ví nguồn cuối cùng về 0.

<figure><img src="../.gitbook/assets/ton-batch-collect-target-2026-12.png" alt="Đặt mục tiêu thu gom"><figcaption><p>Khung đỏ: điền địa chỉ thu gom</p></figcaption></figure>

### 3. Nhập ví nguồn

Trong 「Nhập ví nguồn」dán cụm từ khôi phục hoặc private key, mỗi dòng một cái. Khóa chỉ được giữ trong bộ nhớ của trang hiện tại để ký tại máy, không tải lên, không ghi ra đĩa, không gửi tới bất kỳ máy chủ nào.

Nhập xong trang hiển thị 「Đã nhận diện N ví」và 「Chạy được N ví」, đồng thời liệt kê từng địa chỉ, phiên bản ví và số dư. Ảnh chụp chỉ ghi kết quả nhận diện và danh sách ví, không hiển thị cụm từ khôi phục.

Ví mới tạo có thể hiển thị 「Chưa kích hoạt」: lần thu gom đầu sẽ tự triển khai và kích hoạt ví, trong ví cần đủ TON cho lần triển khai đầu và Gas, trang sẽ báo số dư tối thiểu.

<figure><img src="../.gitbook/assets/ton-batch-collect-wallets-2026-12.png" alt="Nhập ví nguồn"><figcaption><p>Khung đỏ: số ví đã nhận diện/chạy được; bên dưới là danh sách ví</p></figcaption></figure>

### 4. Kiểm tra phí và bắt đầu thu gom

* **Phí dịch vụ**: 0.02 TON/ví thu gom thành công;
* **Dự phòng phí mạng**: khoảng 0.001 TON/ví;
* Chỉ ví thu gom thành công mới bị thu phí dịch vụ; địa chỉ bất thường không bị trừ tiền.

Xác nhận địa chỉ đích, số ví chạy được và tổng phí đều đúng rồi nhấp 「Bắt đầu thu gom」. Công cụ ký và gửi lần lượt từng ví, xong sẽ hiển thị kết quả từng ví.

<figure><img src="../.gitbook/assets/ton-batch-collect-ready-2026-12.png" alt="Bắt đầu thu gom"><figcaption><p>Khung đỏ: kiểm tra phí phía trên rồi nhấp 「Bắt đầu thu gom」</p></figcaption></figure>

## Kết quả và lưu ý

* Trang báo thành công và số dư địa chỉ đích tăng lên nghĩa là ví đó đã thu gom xong.
* Mỗi trang xử lý tối đa 200 ví; vượt quá hãy chia nhiều lần.
* Mỗi ví thu gom thành công thu 0.02 TON phí dịch vụ, Gas mạng tính riêng; ví thất bại không thu phí dịch vụ.
* Thu gom toàn bộ TON thì số dư ví nguồn về 0; muốn giữ lại một ít Gas thì điền số lượng cố định vào 「Mỗi ví chuyển bao nhiêu」.
* Private key chỉ dùng tại máy, nhưng vẫn nên thao tác bằng ví tạm chuyên dụng và chạy thử trên vài ví trước.

## Câu hỏi thường gặp

### Q: Private key có bị tải lên không?

**A:** Không. Khóa chỉ được giữ trong bộ nhớ của trang hiện tại để ký tại máy, không tải lên, không ghi ra đĩa, không gửi tới máy chủ.

### Q: Vì sao một số ví thu gom thất bại?

**A:** Thường là do số dư không đủ trả phí dịch vụ và Gas, địa chỉ hoặc khóa sai định dạng, mạng tắc nghẽn. Sửa các địa chỉ bất thường rồi chạy lại.

### Q: 0.02 TON là trả cho cái gì?

**A:** Là phí dịch vụ nền tảng cho mỗi ví thu gom thành công, Gas mạng tính riêng; ví thất bại không bị thu phí dịch vụ.

### Q: Có giữ lại một ít số dư trong ví nguồn được không?

**A:** Được. Điền số cố định vào 「Mỗi ví chuyển bao nhiêu」, công cụ chỉ chuyển đúng số đó, số dư còn lại giữ trong ví nguồn.

### Q: Thu gom Jetton có chuyển theo TON không?

**A:** Không chuyển tài sản TON, nhưng mỗi ví nguồn vẫn cần TON để trả Gas mạng.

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
