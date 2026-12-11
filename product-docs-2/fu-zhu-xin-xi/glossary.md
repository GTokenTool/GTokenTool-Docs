---
---

# Bảng thuật ngữ thường dùng

{% hint style="success" %}
**Ghi chú**: ví dụ trong tài liệu này lấy BNB Chain làm chuẩn, nhưng áp dụng được cho mọi chain tương thích EVM, gồm Base, Ethereum mainnet, X Layer, Polygon và các L2 khác.

Các mạng này có logic nền tảng và cách tương tác gần như giống nhau; bạn chỉ cần thay cấu hình mạng và coin gốc theo chain đang dùng là hiểu được các khái niệm và ý nghĩa cơ bản theo tài liệu này.
{% endhint %}

### Khái niệm cơ bản

| Thuật ngữ | Mô tả |
| --- | --- |
| Giao dịch (Tx) | Thao tác thay đổi trạng thái trên chuỗi (chuyển tiền / gọi hợp đồng). |
| **Hash giao dịch (Tx Hash)** | **Mã định danh duy nhất của giao dịch, dùng để tra trạng thái.** |
| Nonce | Số giao dịch tài khoản đã gửi; có thể dùng cùng Nonce + Gas cao hơn để thay giao dịch chưa xác nhận. |
| Gas / Gas Price / Gas Limit | Phí thực thi / giới hạn đơn giá; đơn vị thường dùng là Gwei. |
| Đơn vị BNB | 1 BNB = 10^9 Gwei = 10^18 Wei. |
| Node RPC | Cổng giao tiếp với chain (HTTP/WS). |
| Số xác nhận | Số block được thêm sau đó; càng nhiều xác nhận càng an toàn. |
| EOA / Tài khoản hợp đồng | Tài khoản bên ngoài do khóa riêng tư kiểm soát; tài khoản hợp đồng do code kiểm soát. |

### Token và tiêu chuẩn

| Thuật ngữ | Mô tả |
| --- | --- |
| **BEP-20** | **Tiêu chuẩn token đồng nhất của BSC (tương tự ERC-20).** |
| **BEP-721 / 1155** | **Tiêu chuẩn NFT và tiêu chuẩn hỗn hợp (tương tự ERC-721/1155).** |
| BEP-2 (chain Beacon) | Tiêu chuẩn token của BNB Beacon Chain (không phải EVM), không tương thích BEP-20, cần cầu nối để chuyển đổi. |
| WBNB (Wrapped BNB) | Bọc BNB gốc thành token BEP-20 cho dễ tương tác với hợp đồng. |
| Decimals (số chữ số thập phân) | Độ chính xác của token, thường là 18. |
| Mint / Burn | Tăng phát / đốt số lượng token. |
| BEP-95 (đốt phí) | Tầng mạng đốt một phần phí Gas theo thời gian thực, tạo cơ chế giảm phát cho BNB (không liên quan tới hợp đồng token). |
| Tokenomics | Thiết kế kinh tế token: thuế, phân bổ, mở khóa… |

### Giao dịch và phê duyệt

| Thuật ngữ | Mô tả |
| --- | --- |
| Approve / Allowance (phê duyệt / hạn mức) | Cho phép hợp đồng tiêu token của bạn; có thể Revoke thu hồi bất cứ lúc nào. |
| Permit (EIP-2612) | Phê duyệt bằng chữ ký, tiết kiệm một lần approve on-chain. |
| Trượt giá (Slippage) | Mức biến động giá có thể chấp nhận. |
| Thay thế giao dịch (Speed Up/Cancel) | Dùng Gas cao hơn, cùng Nonce để ghi đè giao dịch chưa xác nhận. |
| Revert (hoàn tác) | Thực thi thất bại nhưng vẫn tốn Gas. |
| Batch/Multicall (gọi hàng loạt) | Thực hiện nhiều thao tác trong một lần. |

### DEX và thanh khoản (AMM)

| Thuật ngữ | Mô tả |
| --- | --- |
| AMM | Mô hình tạo lập thị trường tự động (như mô hình tích số không đổi), không cần sổ lệnh. |
| Bể thanh khoản (LP Pool) | Hai loại tài sản được bơm vào theo tỷ lệ để phục vụ giao dịch. |
| Token LP | Đại diện cho phần góp trong bể và quyền hưởng phí của bạn. |
| Router/Factory (định tuyến / nhà máy) | Điểm vào hoán đổi và hợp đồng tạo cặp giao dịch. |
| Nhiều chặng (Multi-Hop) | Đi qua nhiều bể để đổi được giá tốt hơn. |
| Ảnh hưởng giá (Price Impact) | Mức tác động tức thời của lệnh bạn đặt lên giá trong bể; càng lớn thì giá khớp càng lệch kỳ vọng. |
| Tổn thất tạm thời (IL) | Khoản lỗ tiềm tàng của việc làm market maker so với chỉ nắm giữ. |

### An toàn: nhất định phải đọc

| Thuật ngữ | Mô tả |
| --- | --- |
| **Cụm từ khôi phục / khóa riêng tư** | **Chứng từ gốc của tài sản, tuyệt đối không chụp màn hình / dán / tải lên.** |
| **Rủi ro phê duyệt vô hạn** | **Hạn mức tối đa có thể bị lợi dụng; nên phê duyệt theo hạn mức và định kỳ Revoke.** |
| Giới hạn giao dịch / số dư tối đa (MaxTx / MaxWallet) | Một số token đặt trần cho mỗi giao dịch và số dư mỗi địa chỉ; vượt trần sẽ thất bại hoặc không bán được, trước khi đặt lệnh phải xác nhận con số hiện tại và mức trần. |
| Rug Pull | Rút LP hoặc tăng phát rồi xả hàng khiến giá sụp. |
| Blacklist / thuế / công tắc giao dịch | Admin có thể thay đổi, phải kiểm tra quyền của hợp đồng. |
| Proxy nâng cấp được (Proxy) | Có thể thay hợp đồng logic, cần multisig + timelock. |
| Địa chỉ hợp đồng giả | Chỉ tin nguồn chính thống và thông báo chính thức. |
| MEV/sandwich | Bị chèn trước chèn sau vì trượt giá quá lớn. |
| Airdrop/Dusting (tấn công bụi) | Token lạ chuyển vào số lượng nhỏ để dụ bạn tương tác hoặc phê duyệt; không tương tác hay phê duyệt token không rõ nguồn gốc. |

{% hint style="info" %}
**Checklist tự kiểm tra tối thiểu:**

* Hợp đồng đã được xác minh chưa?
* Quyền admin có thể đổi thuế / blacklist / tạm dừng / tăng phát không?
* LP đã khóa chưa?
* Có multisig + timelock chưa?
{% endhint %}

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
