---
description: "Tạo pool staking NFT: người dùng stake NFT của bộ sưu tập chỉ định, nhận thưởng theo giây, hỗ trợ thời gian khóa và hoa hồng giới thiệu."
---

# Tạo staking NFT đào coin

Staking NFT đào coin là đưa NFT vào pool để token thưởng sinh ra liên tục theo thời gian. Người dùng stake được nhiều NFT một lúc, thưởng cộng dồn theo giây và nhận bất cứ lúc nào, rút thì lấy lại đúng bộ NFT đó.

Quy trình tạo về cơ bản giống [Tạo staking đào coin](create-mining.md), chỉ khác tài sản stake từ ERC-20 chuyển thành bộ sưu tập NFT.



## Chuẩn bị

1. Một ví EVM ([Hướng dẫn cài MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), trong ví có coin gốc để trả phí triển khai và Gas.
2. **Địa chỉ hợp đồng NFT** cần nhận. Pool chỉ nhận NFT thuộc bộ sưu tập này; trước khi stake, người dùng phải approve NFT.
3. **Token thưởng**: thưởng người dùng đào được, do ví người tạo phát. Chuẩn bị đủ theo 「thưởng mỗi ngày × số ngày」.
4. Quyết định có đặt thời gian khóa và hoa hồng giới thiệu hay không.

## Các bước thao tác

### 1. Kết nối ví và chọn mạng

Mở [https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56), kết nối ví và chọn mạng.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-form.png" alt=""><figcaption><p>Điền tham số staking NFT đào coin</p></figcaption></figure>

### 2. Điền tham số đào coin

<figure><img src="../.gitbook/assets/en-ft-nftstaking-fields.png" alt=""><figcaption><p>Điền hợp đồng NFT, token thưởng và thưởng mỗi ngày</p></figcaption></figure>

* **Thời gian bắt đầu**: đến giờ này mới bắt đầu tính lãi.
* **Thời gian đào (ngày)**: pool chạy bao nhiêu ngày.
* **Địa chỉ hợp đồng NFT**: chỉ nhận NFT thuộc bộ sưu tập này.
* **Token thưởng**: địa chỉ token thưởng người dùng đào được.
* **Địa chỉ chủ sở hữu**: quản trị pool, sửa được thông tin dự án và thời gian khóa, mặc định là ví hiện tại.
* **Thưởng mỗi ngày**: mỗi ngày phát bao nhiêu token thưởng, cho phép số lẻ.

### 3. Các giới hạn tùy chọn

<figure><img src="../.gitbook/assets/en-ft-nftstaking-limits.png" alt=""><figcaption><p>Đặt thời gian khóa, hạn mức mỗi địa chỉ và các giới hạn tùy chọn</p></figcaption></figure>

Bật công tắc tương ứng rồi đặt được:

* **Stake tối đa / Stake tối thiểu**: giới hạn số NFT mỗi địa chỉ stake.
* **Hoa hồng giới thiệu (%)**: người mời được chia từ thu nhập đào của cấp dưới.
* **Thời gian khóa (ngày)**: stake xong phải chờ ngần ấy ngày mới rút được; điền 0 là không khóa.

Trang tự tính tổng số thưởng theo thời gian thực; trước khi gửi, đối chiếu số dư token thưởng.

### 4. Kiểm tra phí và tạo

Kiểm tra tham số rồi nhấp `Xác nhận tạo staking NFT`, approve token thưởng và trả phí triển khai cùng Gas trong ví. Triển khai xong, pool xuất hiện ngay trong [Danh sách staking NFT](https://www.gtokentool.com/miningListnft).

<figure><img src="../.gitbook/assets/en-ft-nftstaking-submit.png" alt=""><figcaption><p>Kiểm tra phí rồi xác nhận tạo staking NFT</p></figcaption></figure>

## Kết quả và lưu ý

* Người dùng tìm pool trong [Danh sách staking NFT](https://www.gtokentool.com/miningListnft), vào trong là stake nhiều NFT một lúc, rút và nhận thưởng được.
* Trang pool hiển thị số người tham gia, tổng stake, thời gian bắt đầu/kết thúc, tổng lượng phát, thời gian khóa, cùng bộ sưu tập NFT được nhận và token thưởng.
* Chủ sở hữu trong [Quản lý pool](https://www.gtokentool.com/mining/info?chainId=56) sửa được tên dự án, giới thiệu, liên kết mạng xã hội và thời gian khóa; các tham số như thưởng, thời gian, hạn mức không sửa được sau khi tạo.
* Trong thời gian stake, NFT do pool giữ và trả lại đúng bộ tokenId khi rút.

## Câu hỏi thường gặp

### Q: NFT nào stake được?

**A:** Chỉ NFT thuộc bộ sưu tập đã chỉ định lúc triển khai pool. Trang pool hiển thị địa chỉ bộ sưu tập, stake thì đối chiếu trước.

### Q: Một lần stake được mấy NFT?

**A:** Chọn nhiều NFT một lúc được. Giới hạn trên của trang phụ thuộc số NFT bạn đang giữ thuộc bộ sưu tập đó; mỗi địa chỉ vẫn chịu mức stake tối đa/tối thiểu đã đặt.

### Q: Rút ra có đúng bộ NFT ban đầu không?

**A:** Đúng. Trong thời gian stake, NFT do hợp đồng pool giữ và trả lại đúng bộ tokenId khi rút.

### Q: Trong thời gian khóa có rút được không?

**A:** Không. Thời gian khóa tính từ lần stake cuối, hết hạn mới rút được; trong thời gian khóa vẫn nhận được phần thưởng đã sinh ra.

### Q: Quỹ thưởng cạn thì sao?

**A:** Vẫn stake được nhưng không sinh thêm thu nhập mới; đội dự án phải nạp thêm token thưởng thì mới phát tiếp.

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
