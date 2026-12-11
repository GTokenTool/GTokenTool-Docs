---
description: "Những điều người mới cần nắm trước khi phát hành token và thêm pool trên Solana: loại pool, ý nghĩa các quyền, khác biệt giữa nội bộ và phát hành một cú nhấp."
---

# Kiến thức thiết yếu cho người mới Solana

Trước khi làm token và thanh khoản trên Solana, hãy phân biệt loại pool, ý nghĩa các quyền, cùng khác biệt giữa 「nội bộ」và 「phát hành một cú nhấp」, sẽ tránh được nhiều sai sót.

## Chuẩn bị

1. Đã cài ví (xem [Hướng dẫn cài Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Trong ví có một ít SOL để trả phí mạng và phí dịch vụ công cụ.
3. Xác định rõ bạn muốn làm gì: phát hành token chuẩn + tự tạo pool, hay chơi nội bộ kiểu Pump.

## Các điểm chính

### Các loại pool thường gặp (trong hệ Raydium)

* **AMM / AMM V4 (thường gọi là pool chuẩn V2)**: gắn với thị trường OpenBook; chọn AMM V4 trong CreatePool của GTokenTool là tự tạo được thị trường. Đường truyền thống này hỗ trợ Token-2022 yếu hơn.
* **CPMM**: pool tích hằng mới hơn, thường **không cần** tự tạo OpenBook, hợp với Token-2022 hơn.
* **CLMM**: thanh khoản tập trung (tư duy giống Uniswap V3), đặt được khoảng giá, tham số phức tạp hơn, cũng làm được vùng tạo lập thị trường 「ổn định」hơn.

Trên GTokenTool, các lối vào này đều nằm trong [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).

### Mỗi quyền dùng để làm gì

* **Từ bỏ quyền cập nhật**: không đổi được tên, logo hay metadata nữa.
* **Từ bỏ quyền đóng băng**: không đóng băng được tài khoản token của người nắm giữ nữa; nhiều DEX yêu cầu đã từ bỏ quyền đóng băng mới cho tạo pool.
* **Từ bỏ quyền mint thêm**: không mint thêm được, tổng cung cố định.

Sau khi từ bỏ thường **không khôi phục được**, hãy tính trước khi phát hành.

### Nội bộ và phát hành một cú nhấp

| Loại             | Nguồn vốn                                                                               | Token về đâu            | Mức kiểm soát      |
| -------------- | --------------------------------------------------------------------------------- | --------------- | -------- |
| Phát hành nội bộ (kiểu Pump) | Thường do đường cong giao thức/cơ chế nội bộ xử lý                                                                     | Dự án chưa chắc nắm toàn bộ lượng lưu hành ngay từ đầu | Bị cơ chế ràng buộc nhiều    |
| Phát hành một cú nhấp (SPL)      | Phải tự [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) | Token thường về ví của bạn trước      | Quyền và việc thêm pool chủ động hơn |

### Thêm pool có bắt buộc nạp hết tổng cung không?

Không. Lần nạp đầu chỉ cần một phần tổng cung, để lại bao nhiêu tùy bạn (không vượt số dư ví và giới hạn tổng cung).

### Pool có bị mua hết về 0 không?

Với tích hằng, token trong pool giảm dần khi có người mua và giá tăng lên, về lý thuyết tiệm cận 0 chứ không 「mua sạch」được. **Đừng** chuyển token thẳng vào địa chỉ pool để nạp; chuyển nhầm có thể gây thiệt hại.

### Tiền người khác mua token đi vào ví ai?

Tiền mua đi vào **dự trữ của pool**, không tự động vào địa chỉ dự án. Muốn hiện thực hóa qua thanh khoản, dự án phải [rút thanh khoản](../liquidity-management/remove-liquidity.md) theo quy tắc (với điều kiện còn LP và LP chưa bị đốt/khóa).

## Câu hỏi thường gặp

### Q: Muốn chống rút pool thì làm sao?

**A:** Có thể [đốt thanh khoản](../liquidity-management/burn-liquidity.md) hoặc [khóa LP](../lock/create-lock.md); hai cách khác nghĩa: đốt là từ bỏ vĩnh viễn quyền lợi, khóa là không động được cho đến khi hết hạn.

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
