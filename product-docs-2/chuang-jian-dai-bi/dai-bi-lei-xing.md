---
description: "Khác biệt cơ chế và gợi ý chọn trong 7 loại token: chuẩn, chia thưởng lỗ đen, hoàn lưu marketing, chia thưởng người giữ, chia thưởng LP, lãi theo số dư, chia thưởng NFT"
---

# Loại token (7 loại)

Chọn một lần trong “Chọn loại token”ở trang tạo; loại quyết định cơ chế giao dịch và cấu trúc phí của hợp đồng. Chọn sai chỉ còn cách triển khai lại; hãy đối chiếu bảng dưới để xác nhận nhu cầu trước.

## Video hướng dẫn

{% embed url="https://youtu.be/ez5duspVQEc" %}

| Loại | Cơ chế | Phù hợp | Phí BSC | Lưu ý |
| --- | --- | --- | --- | --- |
| [Token chuẩn](../evm/start/duo-lian-zhi-chi.md) | Không thuế giao dịch, không cơ chế thêm, hợp đồng sạch | Dự án cần hợp đồng phổ thông, tự vận hành sau | 0.05 BNB | Ví, DEX, trình duyệt khối đều nhận diện là token chuẩn |
| [Chia thưởng lỗ đen](black-hole-dividends.md) | Phí giao dịch vào địa chỉ lỗ đen để đốt, chuyển thành trọng số chia thưởng | Muốn mô hình giảm phát, dùng khối lượng giao dịch nuôi người giữ | 0.01 BNB; trừ 0.25% mỗi giao dịch | Logic phức tạp, Gas giao dịch cao, không khuyến nghị trên chuỗi Gas cao |
| [Hoàn lưu marketing](liquidity-generator-token.md) | Thuế giao dịch hoàn về ví marketing và tự mua lại bổ sung thanh khoản | Có ngân sách quảng bá dài hạn, cần vốn vận hành liên tục | 0.05 BNB | Thuế mua và bán đặt riêng được |
| [Chia thưởng người giữ](baby-token.md) | Chia thuế giao dịch bằng token chủ đạo theo tỷ lệ nắm giữ | Dự án cộng đồng, khuyến khích nắm lâu | 0.05 BNB | Đặt được ngưỡng bắt đầu chia và số nắm tối thiểu; Gas cao |
| [Thêm pool (chia thưởng LP)](add-pool-lp-dividend-token.md) | Thuế giao dịch chia theo tỷ lệ cho người nắm LP | Muốn làm sâu pool, giảm trượt giá | 0.05 BNB | Người dùng phải thêm thanh khoản trước mới có LP để chia |
| [Lãi theo số dư (lãi kép)](interest-bearing-token.md) | Giữ trong ví là tự động lãi kép, số dư tăng theo thời gian | Khuyến khích nắm lâu, không vội bán | 0.05 BNB | Trước khi bật lãi kép sửa được tham số, bật rồi khóa; tắt lãi kép thì không sinh lãi, có thể bật lại sau |
| [Chia thưởng NFT + LP](nft-dividend-token.md) | Thuế giao dịch chia đồng thời cho người giữ NFT và LP | Đã có cộng đồng NFT, muốn gắn NFT với token | 0.05 BNB | Cần có hợp đồng NFT trước, chỉnh được trọng số chia giữa NFT và LP |

Bảng là giá token chuẩn trên BSC. ETH, Base, Arbitrum 0.02 ETH, X Layer 0.2 OKB, Core 1 CORE; chuỗi và loại khác lấy theo hiển thị trên trang tạo; Gas on-chain tính riêng. Phạm vi loại thực tế chọn được trên từng chuỗi lấy theo trang tạo.

## Cách chọn: trả lời ba câu hỏi trước

1. **Có cần thuế giao dịch không?** Không cần thì chọn token chuẩn, hợp đồng đơn giản hơn, sau này nối công cụ cũng ít hạn chế.
2. **Thuế chia cho ai?** Chia cho người giữ thì chọn chia thưởng người giữ; hoàn lưu quảng bá chọn hoàn lưu marketing; làm sâu pool chọn chia thưởng LP; làm giảm phát chọn chia thưởng lỗ đen.
3. **Còn tài sản nào khác không?** Có cộng đồng NFT thì cộng thêm chia thưởng NFT; muốn chơi tăng trưởng lãi kép thì chọn lãi theo số dư.

## Tỷ lệ phí không phải nền tảng ăn chia

Mức 0.25% trừ theo giá trị giao dịch của chia thưởng lỗ đen do hợp đồng token thực hiện, khác với phí dịch vụ nền tảng. Phí dịch vụ nền tảng chỉ thu một lần khi triển khai; số tiền cụ thể xem [Phí dịch vụ](../fu-wu-fei-yong.md).

## Câu hỏi thường gặp

### Q: Chọn loại có thuế rồi có sửa được thuế sau không?

Tùy hợp đồng của loại đã chọn có mở lối sửa hay không, trang tạo sẽ ghi rõ. Loại không có lối sửa thì thuế cố định ngay khi triển khai.

### Q: Token lãi kép khóa tham số khi nào?

Trước khi bật lãi kép có thể sửa tham số phân bổ; bật lãi kép là khóa, không sửa được nữa. Tắt lãi kép chỉ dừng sinh lãi, sau vẫn bật lại được.

### Q: Một chuỗi có thể vừa phát hành token chuẩn vừa phát hành token chia thưởng không?

Được; hai lần triển khai độc lập, ra hai hợp đồng không liên quan, mỗi lần thu một lần phí dịch vụ nền tảng.

### Q: Kết hợp loại và chuỗi thế nào?

Loại dùng chung trên các chuỗi EVM, quy trình cũng giống nhau. Chọn loại theo trang này, rồi sang [hướng dẫn phát hành từng chuỗi](biao-zhun-dai-bi/README.md) để chọn chuỗi và lối vào.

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

