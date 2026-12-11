---
description: "Upload logo trên Four.meme hoặc nơi công khai để lấy liên kết static, rồi điền vào khu vực Four của GTokenTool."
---

# Hướng dẫn upload logo FOURMEME

Khu vực Four của GTokenTool không lưu ảnh. Logo cần upload trước trên Four.meme (hoặc dịch vụ ảnh công khai khác), lấy liên kết ảnh dạng `https://static.four.meme/...` rồi điền vào Logo URL ở khu vực Four.

## Chuẩn bị

1. Một ảnh logo: JPG / PNG / GIF / SVG, khuyến nghị không quá 1 MB.
2. Trình duyệt mở được trang tạo của Four.meme.
3. Ví BSC ([Hướng dẫn cài MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
4. Khu vực Four của GTokenTool: [https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle).

## Các bước thao tác

### 1. Upload ảnh trên Four.meme, sao chép liên kết static

Mở trang tạo Four.meme và upload logo, sau đó nhấn F12 mở công cụ nhà phát triển, chuyển sang tab Network, lọc `static.four.meme` và sao chép địa chỉ ảnh trả về sau upload.

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>Sau khi upload trên Four.meme, tìm liên kết static.four.meme trong tab Network</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>Sao chép liên kết ảnh</p></figcaption></figure>

Trang Four.meme có thể đổi giao diện; chỉ cần lấy được liên kết ảnh mở trực tiếp trong cửa sổ ẩn danh.

### 2. Dán liên kết vào khu vực Four và tiếp tục tạo

Mở [khu vực Four](https://www.gtokentool.com/bundle), trong 「Thông tin token → Logo URL」dán liên kết vào ô 「Dán liên kết ảnh」.

Xác nhận ảnh xem trước bên trái hiển thị đúng, rồi điền tên token, ký hiệu và mô tả, sau đó làm theo [Hướng dẫn tạo token FOUR và mua theo bó](four-create-and-buy.md) để hoàn tất.

<figure><img src="../.gitbook/assets/en-bz-bundle-logo-url.png" alt=""><figcaption><p>Dán liên kết ảnh static.four.meme vào Logo URL ở khu vực Four</p></figcaption></figure>

## Kết quả và lưu ý

* Ảnh nằm trên Four.meme hoặc dịch vụ ảnh bạn chọn, không qua GTokenTool; GTokenTool chỉ mang liên kết vào tham số tạo.
* Liên kết phải là địa chỉ `https://` công khai truy cập được; `blob:`, đường dẫn file cục bộ hoặc liên kết cần đăng nhập đều không được.
* Liên kết `static.four.meme` ổn định nhất; dùng dịch vụ ảnh khác thì trước hết xác nhận mở được trong cửa sổ ẩn danh.
* Ảnh khuyến nghị không quá 1 MB, hỗ trợ JPG / PNG / GIF / SVG.
* Kiểm tra ảnh xem trước lần nữa trước khi gửi; sau khi tạo, đổi logo có thể bị giới hạn bởi quy tắc Four.meme.

## Câu hỏi thường gặp

### Q: Upload logo ở đâu?

**A:** Upload trên trang tạo Four.meme, làm theo bước 1 để lấy liên kết `static.four.meme`; cũng có thể upload ở dịch vụ ảnh công khai khác và lấy liên kết mở trực tiếp được.

### Q: Liên kết dạng gì?

**A:** Khuyến nghị `https://static.four.meme/...`; liên kết ảnh `https://` khác cũng được nhưng phải công khai truy cập.

### Q: Dán liên kết mà ảnh xem trước không hiện?

**A:** Trước hết xác nhận liên kết mở được trong cửa sổ ẩn danh, không phải `blob:` hay đường dẫn cục bộ; không mở được thì upload lại và sao chép liên kết mới.

### Q: Ảnh kích thước bao nhiêu là phù hợp?

**A:** Khuyến nghị không quá 1 MB, ảnh vuông hiển thị đẹp nhất; hỗ trợ JPG / PNG / GIF / SVG.

### Q: Tạo xong có đổi logo được không?

**A:** Tùy quy tắc Four.meme và hợp đồng token có cho cập nhật metadata không. Kiểm tra ảnh xem trước trước khi gửi để tránh phải sửa sau khi tạo.
