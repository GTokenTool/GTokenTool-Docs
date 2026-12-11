---
description: "Gửi token từ một địa chỉ đến nhiều người nhận cùng lúc. Hỗ trợ nhập CSV; nhiều lần chuyển trong một giao dịch, tiết kiệm tới 90% Gas."
---

# Gửi NFT hàng loạt

**Công cụ gửi NFT hàng loạt của GTokenTool** là giải pháp phân phối on-chain hiệu quả, giải quyết thao tác rườm rà khi chuyển NFT số lượng lớn. Công cụ hỗ trợ **nhập nhiều địa chỉ một lần, thực thi hàng loạt tự động, theo dõi trạng thái gửi theo thời gian thực**. Ưu điểm là tiết kiệm lớn Gas và thời gian thao tác, bảo đảm tài sản đến đúng nơi. Đặc biệt phù hợp **dự án NFT, nghệ sĩ số và người vận hành cộng đồng** cần airdrop marketing, khuyến khích cộng đồng.

## Chuẩn bị

* Kết nối ví và xác nhận mạng; trong ví có coin gốc trả Gas.
* Chuẩn bị địa chỉ hợp đồng NFT.
* Chuẩn bị địa chỉ nhận và tokenId, mỗi dòng một bản ghi.
* Xác nhận ví hiện tại đang giữ các NFT này.

## Các bước thao tác

### 1. Kết nối ví và điền hợp đồng NFT

Mở [Gửi NFT hàng loạt](https://gtokentool.com/sendernft?chainId=56), kết nối ví và điền địa chỉ hợp đồng ERC-721 cần gửi.

<figure><img src="../.gitbook/assets/en-batch2-nft-contract.png" alt=""><figcaption><p>Điền địa chỉ hợp đồng NFT</p></figcaption></figure>

### 2. Approve và điền địa chỉ nhận

Trước hết approve quyền chuyển NFT của hợp đồng cho hợp đồng công cụ hàng loạt (chỉ một lần), rồi điền từng dòng theo 「địa chỉ nhận, TokenID」, mỗi lô tối đa 200 dòng.

<figure><img src="../.gitbook/assets/en-batch2-nft-list.png" alt=""><figcaption><p>Điền địa chỉ nhận và TokenID</p></figcaption></figure>

### 3. Kiểm tra và gửi

Kiểm tra phí dịch vụ rồi nhấp gửi, xác nhận giao dịch trong ví.

<figure><img src="../.gitbook/assets/en-batch2-nft-submit.png" alt=""><figcaption><p>Kiểm tra rồi gửi</p></figcaption></figure>

## Kết quả và lưu ý

* Gửi NFT hàng loạt không thu phí nền tảng, chỉ trả Gas.
* Mỗi tokenId chỉ chuyển được một lần; số địa chỉ và tokenId phải tương ứng.
* Trước khi gửi nên chạy thử lượng nhỏ, xác nhận hợp đồng và tokenId đúng.

## Câu hỏi thường gặp

### Q: Phí tính thế nào?

**A:** Dùng miễn phí, chỉ trả Gas.

### Q: Gửi nhầm có thu hồi được không?

**A:** Giao dịch on-chain không thu hồi được; kiểm tra kỹ rồi mới gửi.

### Q: Gửi thất bại có hoàn lại không?

**A:** NFT thất bại tự hoàn về ví gốc.
