---
description: "Tạo pool staking đào coin: đặt thưởng mỗi ngày, thời gian đào, thời gian khóa và hoa hồng giới thiệu; người dùng stake token để nhận thưởng theo giây."
---

# Tạo staking đào coin

Staking đào coin là cách đưa token vào pool để một loại token khác sinh ra liên tục theo thời gian. Người dùng stake càng nhiều, stake càng lâu thì tổng thưởng càng lớn; thưởng cộng dồn theo giây, nhận bất cứ lúc nào, rút stake thì lấy lại đúng số token ban đầu.

Công cụ staking đào coin của GTokenTool triển khai pool trong một cú nhấp: đặt thời gian bắt đầu, thời gian đào, thưởng mỗi ngày và thời gian khóa là xong. Sau khi tạo, người dùng stake, rút và nhận thưởng ngay trên trang pool; đội dự án bổ sung thông tin dự án và chỉnh thời gian khóa trong trang quản lý.



## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), trong ví có coin gốc để trả phí triển khai và Gas.
2. Xác định hai token:
   * **Token stake**: token người dùng gửi vào pool.
   * **Token thưởng**: thưởng người dùng đào được, do ví người tạo phát.
3. Chuẩn bị đủ token thưởng: **tổng thưởng = thưởng mỗi ngày × số ngày đào**. Khi triển khai, hệ thống approve trước cho pool sắp tạo, rồi pool kéo token từ ví người tạo.
4. Quyết định có đặt mức stake tối thiểu/tối đa mỗi địa chỉ, hoa hồng giới thiệu và thời gian khóa hay không.

## Các bước thao tác

### 1. Kết nối ví và chọn mạng

Mở [https://www.gtokentool.com/mining?chainId=56](https://www.gtokentool.com/mining?chainId=56), kết nối ví và chọn mạng. Phí triển khai hiển thị theo mạng hiện tại.

<figure><img src="../.gitbook/assets/en-ft-staking-form.png" alt=""><figcaption><p>Điền tham số đào coin</p></figcaption></figure>

### 2. Điền tham số đào coin

<figure><img src="../.gitbook/assets/en-ft-staking-tokens.png" alt=""><figcaption><p>Điền token stake, token thưởng và thưởng mỗi ngày</p></figcaption></figure>

* **Thời gian bắt đầu**: đến giờ này mới bắt đầu tính lãi, có thể đặt ở tương lai.
* **Thời gian đào (ngày)**: pool chạy bao nhiêu ngày.
* **Token stake**: địa chỉ token ERC-20 người dùng gửi vào.
* **Token thưởng**: địa chỉ token thưởng người dùng đào được. Trang tự đọc tên và độ chính xác.
* **Địa chỉ chủ sở hữu**: quản trị pool, sửa được thông tin dự án và thời gian khóa. Mặc định là ví hiện tại.
* **Thưởng mỗi ngày**: mỗi ngày phát bao nhiêu token thưởng, cho phép số lẻ.

### 3. Các giới hạn tùy chọn

<figure><img src="../.gitbook/assets/en-ft-staking-limits.png" alt=""><figcaption><p>Đặt thời gian khóa, hạn mức mỗi địa chỉ và các giới hạn tùy chọn</p></figcaption></figure>

* **Stake tối đa**: giới hạn mỗi địa chỉ stake tối đa bao nhiêu.
* **Stake tối thiểu**: giới hạn mỗi địa chỉ stake ít nhất bao nhiêu.
* **Hoa hồng giới thiệu (%)**: người mời được chia từ thu nhập đào của cấp dưới.
* **Thời gian khóa (ngày)**: stake xong phải chờ ngần ấy ngày mới rút được; điền 0 là không khóa.

Trang tự tính “tổng số thưởng” theo thời gian thực; trước khi gửi, đối chiếu con số này với số dư token thưởng trong ví.

### 4. Kiểm tra phí và tạo

Cuối trang hiển thị phí dịch vụ triển khai. Kiểm tra tham số rồi nhấp `Xác nhận tạo staking đào coin`, approve token thưởng và trả phí triển khai cùng Gas trong ví. Nếu hạn mức approve đã đủ, bước approve được bỏ qua và triển khai luôn.

<figure><img src="../.gitbook/assets/en-ft-staking-submit.png" alt=""><figcaption><p>Kiểm tra phí triển khai rồi tạo pool</p></figcaption></figure>

## Kết quả và lưu ý

* Pool xuất hiện trong [Danh sách staking đào coin](https://www.gtokentool.com/miningList); người dùng tìm theo địa chỉ token stake rồi vào trang stake.
* Trang pool hiển thị số người tham gia, tổng stake, thời gian bắt đầu/kết thúc, tổng lượng phát, thời gian khóa cùng token stake và token thưởng. Người dùng stake, rút và nhận thưởng tại đây.

<figure><img src="../.gitbook/assets/en-ft-staking-pool-data.png" alt=""><figcaption><p>Dữ liệu on-chain hiển thị trên trang pool</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ft-staking-pool-stake.png" alt=""><figcaption><p>Người dùng stake và nhận thưởng</p></figcaption></figure>

* Chủ sở hữu trong [Quản lý pool](https://www.gtokentool.com/mining/info?chainId=56) có thể:
  * sửa tên dự án, giới thiệu, website, Telegram, Twitter, YouTube; trang stake sẽ hiển thị những thông tin này;
  * sửa thời gian khóa, thời gian mới tính từ lần stake cuối của người dùng;
  * xem lượng stake, số dư thưởng và các thông tin on-chain khác.
* Ngoài thông tin dự án và thời gian khóa, các tham số như thưởng, thời gian, hạn mức không sửa được sau khi tạo.

<figure><img src="../.gitbook/assets/en-ft-staking-console.png" alt=""><figcaption><p>Trang quản lý pool</p></figcaption></figure>

## Câu hỏi thường gặp

### Q: Thưởng được tính thế nào?

**A:** Cộng dồn theo giây. Thưởng mỗi ngày của pool cố định, người dùng chia theo tỷ lệ stake của mình trên tổng stake toàn pool; phần thưởng chờ nhận hiển thị trên trang là ảnh chụp on-chain theo thời gian thực, nhận lúc nào cũng được.

### Q: Token người dùng stake có bị lấy đi không?

**A:** Không. Trong thời gian stake, token do hợp đồng pool giữ và trả lại khi người dùng rút. Người tạo cần chuẩn bị token thưởng, không phải token stake của người dùng.

### Q: Trong thời gian khóa có rút được không?

**A:** Không. Thời gian khóa tính từ lần stake cuối của người dùng, hết hạn mới rút được. Trong thời gian khóa vẫn nhận được phần thưởng đã sinh ra.

### Q: Tạo xong có sửa được thưởng mỗi ngày hoặc thời gian đào không?

**A:** Không. Hai tham số này ghi trong hợp đồng. Chủ sở hữu sửa được thông tin dự án và thời gian khóa; tham số khác thì phải tạo pool mới.

### Q: Quỹ thưởng phát hết thì sao?

**A:** Vẫn stake được nhưng không sinh thưởng mới; đội dự án phải nạp thêm token thưởng thì mới phát tiếp.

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
