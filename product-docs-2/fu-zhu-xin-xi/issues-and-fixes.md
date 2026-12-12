---
---

# Xử lý lỗi thường gặp

Dưới đây là các vấn đề thường gặp xếp theo tình huống, mỗi mục gồm vài bước kiểm tra nhanh và cách xử lý khả thi. Gặp sự cố gấp thì kiểm tra theo trang này trước; vẫn chưa xong thì vào [nhóm Telegram chính thức](https://t.me/gtokentool) của cộng đồng nhờ hỗ trợ.

{% hint style="warning" %}
Trước khi thực hiện bất kỳ thao tác “Reset” hay “Remove” nào, hãy chắc chắn bạn đã sao lưu đúng cụm từ khôi phục / khóa riêng tư! Một thao tác nhầm có thể khiến tài sản không khôi phục được.
{% endhint %}

### 1. Vấn đề kết nối ví

**Biểu hiện:** App không kết nối được ví / không nhận được popup xác nhận.

**Cách kiểm tra:**

1. Xác nhận ví đã mở khóa và đang chạy trên đúng trình duyệt (hoặc app di động).
2. Kiểm tra đang ở đúng mạng (xem phần chọn mạng ở đầu MetaMask).
3. Đóng rồi mở lại tiện ích trình duyệt hoặc app di động; vẫn không được thì thử đổi RPC (dùng node công cộng dự phòng).
4. Nếu dùng tiện ích trình duyệt, xóa cache trang hoặc thử ở chế độ ẩn danh / trình duyệt khác.
5. Kiểm tra xem trình chặn quảng cáo hay tiện ích riêng tư có chặn popup không (tắt đi rồi thử lại).

### 2. Giao dịch thất bại / revert (hợp đồng hoàn tác)

**Biểu hiện:** Giao dịch đã được đóng gói nhưng trạng thái thất bại (reverted), báo revert hoặc kèm mô tả lỗi bên trong.

**Cách kiểm tra:**

1. Xem lý do thất bại chi tiết của tx đó trên trình duyệt khối (đôi khi có trả về chuỗi thông báo revert).
2. Kiểm tra tham số đầu vào: địa chỉ đích, số lượng, tên phương thức hợp đồng có đúng không.
3. Với chuyển ERC20: xác nhận người gửi đã approve đủ hạn mức cho hợp đồng.
4. Nếu là gọi hợp đồng, kiểm tra logic hợp đồng (ví dụ: hợp đồng có whitelist, số dư tối thiểu, công tắc tạm dừng…). Liên hệ nhà phát triển hợp đồng hoặc đọc tài liệu công khai của hợp đồng.
5. Với tạo/triển khai token thất bại, chú ý tham số khởi tạo và constructor của hợp đồng có đúng không.

**Gợi ý xử lý:**

* Tái hiện trên testnet trước (rất khuyến khích).
* Nếu là vấn đề allowance, gọi approve trước rồi mới chuyển/hoán đổi.
* Nếu do logic của hợp đồng, cần nhà phát triển sửa hoặc làm theo yêu cầu của hợp đồng.

### 3. Thiếu Gas / ước lượng Gas thất bại

**Biểu hiện:** Gửi giao dịch bị từ chối (insufficient funds), ước lượng Gas thất bại, hoặc treo mãi ở trạng thái pending.

**Cách kiểm tra:**

1. Xác nhận trong tài khoản có đủ coin gốc (coin trả Gas của chain, ví dụ ETH/BNB/OKB/XPL), không phải số dư token.
2. Với các chain hỗ trợ trả hộ hoặc trả bằng stablecoin, kiểm tra xem có cần thêm một ít coin gốc làm phí tối thiểu không.
3. Nếu giao dịch pending quá lâu, dùng “Speed up”(tăng phí để thay thế) hoặc “Cancel”(gửi một tx rỗng cùng nonce với Gas cao hơn để thay thế) trong ví.
4. Nếu ví không ước lượng được Gas, thử đổi RPC (tạm chuyển sang Infura/Alchemy/node công cộng) rồi gửi lại.
5. Nếu ước lượng thất bại thường xuyên, có thể do node RPC hoặc hợp đồng tính toán quá nhiều khiến ước lượng quá thời gian; nên dùng node trả phí hoặc chia nhỏ lời gọi hợp đồng (giảm độ phức tạp mỗi lần).

### 4. Giao dịch kẹt ở trạng thái pending

**Biểu hiện:** Giao dịch pending mãi, không thất bại cũng không được xác nhận.

**Cách kiểm tra:**

1. Trên trình duyệt khối, so Gas Price của giao dịch với Gas Price trung bình của chain xem có thấp hơn không.
2. Nếu thấp hơn, dùng tính năng Speed Up của ví để thay bằng mức Gas Price cao hơn; hoặc dùng “thay thế giao dịch”(same nonce, higher fee) ở ví nâng cao.
3. Muốn hủy thì gửi một giao dịch “hủy” cùng nonce, Gas Price cao hơn nhưng không thực hiện thao tác gì (chú ý rủi ro, và chắc chắn đã sao lưu cụm từ khôi phục trước khi làm).
4. Nếu node RPC có vấn đề (node không đồng bộ), đổi node rồi tra lại.

### 5. Đã chuyển token nhưng không hiện số dư / hợp đồng chưa xác minh

**Biểu hiện:** tx báo thành công nhưng trang ví không hiện số dư token, hoặc hợp đồng chưa được xác minh trên trình duyệt khối.

**Cách kiểm tra:**

1. Xác nhận đang xem số dư ở đúng mạng (có khi token bị gửi sang chain khác).
2. Nếu là token mới, thêm token thủ công trong ví (dùng địa chỉ hợp đồng và tiêu chuẩn token của chain).
3. Hợp đồng chưa xác minh: tìm địa chỉ hợp đồng trên trình duyệt khối (Etherscan / BaseScan / BscScan / PlasmaScan); nếu chưa xác minh, có thể liên hệ bên phát hành hoặc gửi mã nguồn xác minh theo hướng dẫn của trình duyệt khối.
4. Nếu địa chỉ hợp đồng là 0x…, giao dịch báo thành công và log có sự kiện Transfer thì trên chuỗi đã có chuyển khoản, chỉ là ví chưa hiển thị metadata của token đó.

**Gợi ý xử lý:**

* Thêm thủ công địa chỉ hợp đồng token và số chữ số thập phân (decimals).
* Khuyến khích bên dự án công khai và xác minh mã nguồn hợp đồng trên chuỗi để tăng độ tin cậy với người dùng.

### 6. Phê duyệt (approve) và rủi ro bị đánh cắp

**Biểu hiện:** Đã phê duyệt cho hợp đồng nhưng không thu hồi được, hoặc lo bị đánh cắp.

**Cách kiểm tra và gợi ý:**

1. Dùng Revoke.cash / Etherscan Token Approvals để xem và thu hồi các khoản phê duyệt lớn hoặc không còn dùng.
2. Không cấp phê duyệt unlimited (vô hạn) cho hợp đồng lạ; ưu tiên đặt hạn mức tối thiểu hoặc phê duyệt một lần.
3. Định kỳ kiểm tra danh sách phê duyệt, cần thì thu hồi các khoản rủi ro cao.

### 7. Ví báo “sai mạng” hoặc tham số chain sai

**Biểu hiện:** MetaMask báo lỗi “đã kết nối sai mạng” hoặc giao dịch thất bại với thông báo chain ID không khớp.

**Cách kiểm tra:**

1. Kiểm tra RPC URL và Chain ID trong phần cài đặt mạng của ví có khớp với chain bạn muốn thao tác không.
2. Nếu dùng RPC tùy chỉnh, xác nhận RPC đã nhập khớp với Chain ID và Symbol.
3. Với chain mới (như Plasma, X Layer), nhất định phải kiểm tra xem có cần thêm coin trả Gas riêng (OKB, XPL…) không.

### 8. Vấn đề thường gặp với ví phần cứng (Ledger/Trezor)

**Biểu hiện:** Ký mãi không xong / thiết bị không nhận được yêu cầu ký.

**Cách kiểm tra:**

1. Chắc chắn firmware của ví phần cứng và ứng dụng quản lý (Ledger Live) đã cập nhật bản mới nhất.
2. Khi kết nối ví phần cứng, dùng phần mềm cầu nối chính thức (như Ledger Live hoặc tiện ích trình duyệt tương ứng).
3. Nếu bị từ chối ký, kiểm tra xem thông tin giao dịch hiển thị trên ví phần cứng có đúng không (số tiền, địa chỉ nhận, chain).
4. Một số lời gọi hợp đồng phức tạp cần xác nhận thủ công dữ liệu bổ sung trên ví phần cứng; đọc kỹ rồi xác nhận.

### 9. Lệnh tự cứu thường dùng (người dùng nâng cao)

* Đổi RPC: thêm/chuyển sang node ổn định (Infura/Alchemy/QuickNode) trong cài đặt mạng của ví.
* Reset tài khoản MetaMask (chỉ xóa lịch sử giao dịch cục bộ, không xóa tài sản): “Settings → Advanced → Reset Account”. Trước khi reset nhớ chắc chắn đã sao lưu cụm từ khôi phục.
* Xem nonce và thay thế giao dịch: dùng trình duyệt khối xem nonce mới nhất rồi gửi giao dịch mới cùng nonce để ghi đè giao dịch cũ.

**Lưu ý:** Khi dùng GTokenTool, 90% vấn đề đến từ **cấu hình ví** hoặc **vấn đề mạng**.

{% hint style="success" %}
1. Tải lại trang + đổi mạng.
2. Xóa cache ví (MetaMask: Settings > Advanced > Reset).
3. Kiểm tra trạng thái Tx Hash trên trình duyệt khối.
{% endhint %}

### Danh sách lỗi và cách xử lý nhanh

| Thông báo lỗi | Nguyên nhân | Cách xử lý |
| :---: | :---: | :---: |
| **Out of Gas** | Gas Limit quá thấp | Tăng Gas Limit thủ công lên 500k+. GTokenTool đã đặt mức an toàn mặc định. |
| **Nonce Too Low/High** | Xung đột Nonce | Ví chờ giao dịch trước được xác nhận, hoặc tự đặt Nonce kế tiếp (tra trên trình duyệt khối). |
| **Insufficient Funds** | Không đủ số dư | Kiểm tra coin trả Gas (BNB/ETH/OKB), chừa lại 0.1 đơn vị. |
| **Replacement Transaction** | Ký trùng | Hủy giao dịch trước, hoặc tăng tốc (thêm Priority Fee). |
| **RPC Error / Network Not Found** | RPC hỏng | Chuyển sang danh sách RPC dự phòng. |
| **User Rejected** | Từ chối ký | Xác nhận popup không sai, kết nối lại ví. |
| **Contract Deployment Failed** | Lỗi mã hợp đồng | Kiểm tra tham số (tổng cung >0, không có ký tự đặc biệt). Kiểm tra lại trên testnet. |
| **Low Gas Price** | Phí ưu tiên quá thấp | Tăng Priority Fee lên 1 Gwei+. |
| **Execution Reverted** | Sai logic hợp đồng | Xem chi tiết Tx, thường gặp khi bể LP không tồn tại. |
| **MetaMask Stuck** | Lỗi ước lượng Gas | Bật "Advanced Gas" và đặt thủ công. |

**Vẫn chưa xử lý được?** Vào [nhóm Telegram chính thức](https://t.me/gtokentool) gửi ảnh chụp màn hình để được hỗ trợ.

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
