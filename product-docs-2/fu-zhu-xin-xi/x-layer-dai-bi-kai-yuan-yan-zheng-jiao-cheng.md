---
description: Xác minh công khai source token X Layer trên trình duyệt OKLink
---

# Hướng dẫn xác minh công khai source token X Layer

Nhiều người tạo token trên GTokenTool xong thì loay hoay không biết công khai source thế nào. Bài này hướng dẫn từng bước xác minh công khai cho token trên X Layer (OK Chain).

## **Công khai source là gì?** <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

Công khai source là đưa toàn bộ mã hợp đồng token ra cho mọi người xem trên trình duyệt khối: ai cũng đọc được code, nhìn một lượt là biết trong đó có backdoor hay không. Mục đích cuối cùng cũng là để người dùng yên tâm.

## **Các bước công khai source token X Layer** <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### **1. Vào trang quản lý token**

Trước tiên mở trang quản lý token: [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

Vào trang rồi, chọn chain X Layer và kết nối ví.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>Kết nối ví và chọn chain X Layer</p></figcaption></figure>

### **2. Chọn token để vào bảng điều khiển**

### **3. Nhấp “Vào trình duyệt khối”**

### **4. Nhấp “Hợp đồng”**

### **5. Nhấp “Đi xác minh hợp đồng”**

### 6. Điền các tham số tương ứng

**Địa chỉ hợp đồng:** nhập địa chỉ hợp đồng token.

**Loại trình biên dịch:** Solidity(SingleFile)

**Phiên bản trình biên dịch:** v0.8.6+commit.11564f7e

Điền xong nhấp “`Tiếp theo`”.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>Điền các tham số tương ứng</p></figcaption></figure>

### 7. Chọn các tham số tương ứng

**Bật tối ưu hóa:** Có

**Số lần tối ưu hóa:** 200

**Dựa trên IR:** Không

**Loại giấy phép công khai source:** MIT License (MIT)

**Phiên bản máy ảo:** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>Chọn các tham số tương ứng</p></figcaption></figure>

### 8. Sao chép mã nguồn

Quay lại bảng điều khiển, nhấp “`Sao chép mã nguồn`”.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>Sao chép mã nguồn</p></figcaption></figure>

Sao chép xong dán vào trang công khai source.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>Dán mã nguồn hợp đồng</p></figcaption></figure>

### 9. Nhấp “Gửi”

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>Nhấp “Gửi”</p></figcaption></figure>

Đợi một lát là công khai source thành công.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>Công khai source thành công</p></figcaption></figure>

Nhấp vào địa chỉ hợp đồng rồi nhấp “`Hợp đồng`” là thấy hợp đồng đã được công khai.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>Mã nguồn hợp đồng đã được xác minh</p></figcaption></figure>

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
