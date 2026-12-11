---
description: Gửi LP token vào địa chỉ hố đen, đốt vĩnh viễn phần thanh khoản này.
---

# Hướng dẫn đốt thanh khoản TON

Công cụ đốt thanh khoản dùng để gửi LP token STON.fi trong ví vào địa chỉ hố đen, loại bỏ vĩnh viễn khỏi lưu thông. Sau khi đốt, không ai đổi lại được số LP này, thanh khoản tương ứng trong pool bị khóa vĩnh viễn; đây là thao tác **không thể đảo ngược**.

Phí dịch vụ nền tảng là **2 TON/thao tác ví**, Gas on-chain trả riêng; hỗ trợ kết nối ví, cũng hỗ trợ nhập private key hoặc cụm từ khôi phục để ký tại máy.

## Chuẩn bị

1. Ví đang giữ LP, hoặc private key/cụm từ khôi phục để nhập.
2. Xác nhận phần LP này không cần đổi lại nữa; đốt xong không khôi phục được.
3. Phí dịch vụ nền tảng 2 TON/thao tác ví, Gas on-chain trả riêng.
4. Nên thử trước một khoản LP nhỏ để chắc chắn thao tác và thông báo trên trang đúng như mong đợi.

## Các bước thao tác

### 1. Mở trang đốt thanh khoản

Mở trang: [https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn)

Đầu trang chọn chế độ thao tác:

* **Thao tác bằng ví**: dùng ví đã kết nối, mỗi bước ký một lần;
* **Thao tác bằng private key**: nhập private key hoặc cụm từ khôi phục, ký tại máy.

<figure><img src="../.gitbook/assets/ton-liq-burn-open-2026-12.png" alt="Đốt thanh khoản"><figcaption><p>Trang đốt thanh khoản</p></figcaption></figure>

### 2. Tìm vị thế LP và chọn

Kết nối hoặc nhập ví xong, nhấp 「Làm mới」, trang liệt kê trong 「Thanh khoản của tôi」các pool mà địa chỉ đang giữ, số dư LP và tỷ trọng. Kiểm tra đúng pool rồi nhấp 「Chọn」.

<figure><img src="../.gitbook/assets/ton-liq-burn-list-2026-12.png" alt="Vị thế LP"><figcaption><p>Khung đỏ: chọn vị thế LP cần đốt</p></figcaption></figure>

### 3. Nhập số lượng đốt và xác nhận không thể đảo ngược

Chọn 25%, 50%, 75%, 100%, hoặc nhập số LP tùy chỉnh. Trang sẽ hiển thị số LP sẽ đốt, giá trị bị khóa vĩnh viễn, cùng thông báo 「Đốt sẽ chuyển LP vào địa chỉ hố đen, không ai lấy lại được」.

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="Số lượng đốt"><figcaption><p>Khung đỏ: chọn 100% hoặc nhập số lượng; bên dưới là cảnh báo không thể đảo ngược</p></figcaption></figure>

### 4. Ký đốt

Kiểm tra pool, số LP và cảnh báo tổn thất tạm thời rồi nhấp 「Đốt LP từ N ví」, xác nhận giao dịch trong ví. Xong thì đối chiếu trên trình duyệt khối TON, số dư LP sẽ giảm.

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="Nút đốt"><figcaption><p>Khung đỏ: kiểm tra rồi nhấp 「Đốt LP từ 1 ví」</p></figcaption></figure>

## Kết quả và lưu ý

* Giao dịch thành công, LP token được gửi vào địa chỉ hố đen, phần thanh khoản này ở lại vĩnh viễn trong pool và không đổi lại được.
* Phí dịch vụ nền tảng 2 TON/thao tác ví, Gas on-chain trả riêng; nhiều ví thì ký riêng và tính phí riêng.
* Đốt không thiêu token trong pool, chỉ tiêu hủy chứng chỉ LP tương ứng; tài sản trong pool vẫn còn nhưng quyền kiểm soát phần này bị từ bỏ vĩnh viễn.
* Đốt không thể đảo ngược, hãy xác nhận pool, số LP và ảnh hưởng đến dự án trước khi ký.

## Câu hỏi thường gặp

### Q: Đốt LP có thiêu token trong pool không?

**A:** Không. Token vẫn ở trong pool, nhưng chứng chỉ LP của phần tương ứng bị tiêu hủy vĩnh viễn nên phần thanh khoản này không đổi lại được nữa.

### Q: Đốt xong có khôi phục được không?

**A:** Không. LP được chuyển vào địa chỉ hố đen, không ai lấy lại được, thao tác không thể đảo ngược.

### Q: Đốt và rút thanh khoản khác nhau thế nào?

**A:** Rút thanh khoản sẽ đốt LP và đổi lại tài sản hai bên; đốt thanh khoản chỉ đốt LP, khóa vĩnh viễn thanh khoản tương ứng trong pool.

### Q: Đốt thu bao nhiêu phí dịch vụ?

**A:** Phí dịch vụ nền tảng 2 TON/thao tác ví, Gas on-chain trả riêng, lấy theo số tiền hiển thị ở trang xác nhận của ví.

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
