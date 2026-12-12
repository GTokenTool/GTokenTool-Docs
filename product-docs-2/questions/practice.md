---
description: "Từ mở trang tạo token đến triển khai thành công: kết nối ví, điền tham số, xác nhận phí"
---

# Thực hành phát hành

Từ mở trang tạo token đến triển khai thành công: kết nối ví, điền tham số, xác nhận phí. Thao tác chi tiết xem hướng dẫn từng tính năng.

## Hướng dẫn liên quan

- [Token chuẩn](../chuang-jian-dai-bi/standard-token.md)
- [So sánh các loại token](../chuang-jian-dai-bi/dai-bi-lei-xing.md)
- [Phí dịch vụ](../fu-wu-fei-yong.md)

Mục này tập trung vào quy trình kỹ thuật phát hành token, từ chọn chuỗi đến triển khai token, diễn giải các khâu kỹ thuật bằng ngôn ngữ dễ hiểu. Các câu hỏi chính gồm:

### 1. Thiết lập tham số cơ bản

* **Tên đầy đủ:** tên của token, ví dụ Bitcoin / Bitcoin, có thể là tiếng Việt, tiếng Anh hoặc kết hợp.
* **Tên viết tắt:** ký hiệu của token, ví dụ BTC, ETH, có thể là tiếng Việt, tiếng Anh hoặc kết hợp.
* **Tổng cung:** số lượng tối đa của token, khuyến nghị điều chỉnh trong khoảng 1 tỷ – 10 tỷ. (Số lượng vào một lần, không chia đợt và không đào ra thêm.)
* **Độ chính xác:** đơn vị chia nhỏ nhất của token, để mặc định là được.
* **Ảnh đại diện:** một số blockchain cho phép tải ảnh, như Solana. Một số không cho, như BSC. Kể cả khi đã tải ảnh cũng không có nghĩa là sẽ hiển thị.

### 2. Giải thích tính năng nâng cao

* **Tăng cung:** có thể mint thêm token tùy ý, khiến số lượng token không có giới hạn.
* **Danh sách đen:** sau khi một địa chỉ bị thêm vào danh sách đen, địa chỉ đó không thể chuyển ra hoặc bán token.
* **Danh sách trắng:** sau khi một địa chỉ được thêm vào danh sách trắng, địa chỉ đó có quyền miễn trừ, ví dụ miễn thuế, miễn giới hạn nắm giữ…
* **Phí đốt:** một phần token trong giao dịch sẽ được đưa vào địa chỉ lỗ đen, tạo cơ chế giảm phát.
* **Phí marketing:** một phần token trong giao dịch tự động chuyển vào ví marketing để dự án làm hoạt động khác.
* **Phí hoàn lưu:** một phần token trong giao dịch tự động thêm vào bể thanh khoản, bảo đảm giao dịch luôn có thanh khoản.
* **Phí chia thưởng người giữ:** một phần token trong giao dịch dùng để mua token chia thưởng và gửi cho người nắm giữ.
* **Phí chia thưởng LP:** một phần token trong giao dịch dùng để mua token chia thưởng và gửi cho người nắm LP.
* **Số token nắm giữ tối đa:** một ví tối đa giữ được bao nhiêu token, ngăn “cá voi”thao túng.
* **Hoa hồng giới thiệu:** người dùng có thể liên kết quan hệ trên-dưới qua airdrop; khi cấp dưới giao dịch, cấp trên nhận phí giới thiệu. Hoa hồng giới thiệu chỉ thêm được tối đa 3 cấp; đơn vị thuế hoa hồng là %.
* **Bật giao dịch thủ công:** sau khi tạo bể thanh khoản, phải tự bật tính năng này thì token mới giao dịch được, nếu không sẽ không giao dịch được.
* **Tăng địa chỉ nắm giữ:** khi người dùng giao dịch, hệ thống airdrop đơn vị token nhỏ nhất đến địa chỉ ngẫu nhiên để tăng số địa chỉ nắm giữ, không vượt quá 10 địa chỉ.
* **Diệt bot:** khi bật giao dịch, nếu phát hiện địa chỉ mua trong thời gian ngắn sẽ bị coi là “bot”và đưa vào danh sách đen, ngăn bot xả hàng.
* **Token chuẩn:** không có tính năng/thuế/quyền gì, chỉ là một token thuần, kiểm tra rủi ro toàn xanh.
* **Chia thưởng người giữ:** người dùng nắm token sẽ nhận cổ tức bằng một loại token khác (như USDT, BNB…).
* **Token hoàn lưu marketing:** chế độ này cho phép đặt thuế tự động thêm thanh khoản, bảo đảm bể thanh khoản không bao giờ cạn. Cũng có thể đặt thuế marketing để tạo thêm thu nhập cho dự án.
* **Token chia thưởng LP:** địa chỉ thêm thanh khoản thành LP có thể nhận thêm thưởng token (thường là USDT hoặc BNB…).
* **Token lãi kép:** người dùng nắm token sẽ tự động được mint lãi kép, khiến số dư tăng dần (các loại cổ tức trước lấy từ giao dịch token, lãi kép lấy từ mint thêm).
* **Chia thưởng NFT + LP:** token dùng để chia thưởng (token này phải có bể tương ứng với cặp giao dịch đã chọn, hoặc cùng loại với bể gốc; bể U chia U, bể BNB chia WBNB).
* **Chia thưởng lỗ đen:** người dùng chuyển token vào địa chỉ lỗ đen để đốt thì có tư cách nhận cổ tức.
* **Giao thức 314:** hợp đồng token có thể giao dịch mà không cần qua Swap.
* **Rune:** người dùng chuyển BNB hoặc ETH vào địa chỉ pre-sale để Mint và nhận token (một cách huy động vốn đầu dự án).
* **Đốt bể gốc:** bể thanh khoản định kỳ đốt một phần token; khi lượng token còn lại (như USDT hoặc BNB) không đổi, giá token tự động tăng.
* **Đào LP:** người dùng thêm thanh khoản thành LP sẽ nhận thưởng đào.

### 3. Khác biệt tính năng giữa các blockchain

* **Chuỗi EVM (BSC, ETH, Base, X Layer…)** ưu điểm: tính năng phong phú nhất, phù hợp logic hợp đồng phức tạp; nhược điểm: chi phí và độ phức tạp thao tác cao; quy tắc riêng: thường không hỗ trợ hiển thị ảnh đại diện trực tiếp.
* **Solana** ưu điểm: độ hot cao; đặt được ảnh đại diện; hỗ trợ tạo token giá ổn định; nhược điểm: tính năng đơn giản, chỉ có token chuẩn, token phí (Token2022) và chia thưởng người giữ; quy tắc riêng: có danh sách đen, mint thêm, cập nhật hồ sơ token…
* **Sui** ưu điểm: đặt được ảnh đại diện; hỗ trợ tạo token giá ổn định; nhược điểm: chỉ một loại token, không đặt được thuế; quy tắc riêng: có danh sách đen, mint thêm, cập nhật hồ sơ token…
* **TRON** ưu điểm: đặt và sửa được ảnh đại diện, mô tả…; nhược điểm: phí phát hành cao; tính năng đơn nhất, hiện chỉ có token chuẩn và token thuần phí; quy tắc riêng: tên là URL, token nhái, token tiếng Trung… dễ bị chặn.
* **TON** ưu điểm: có ảnh đại diện; nhược điểm: tính năng đơn nhất, chỉ hỗ trợ một loại token; quy tắc riêng: có thể mint thêm, cập nhật hồ sơ token.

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
