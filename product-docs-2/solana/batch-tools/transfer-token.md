---
description: "Gửi Solana hàng loạt: ký một lần để gửi SOL hoặc token SPL tới nhiều địa chỉ."
---

# Hướng dẫn gửi hàng loạt Solana

Công cụ gửi hàng loạt của GTokenTool dùng để gửi SOL hoặc token SPL từ **một ví** tới nhiều địa chỉ: điền token, dán hoặc tải lên danh sách địa chỉ nhận kèm số lượng, xác nhận rồi ký theo từng lô. Phù hợp để airdrop, phát thưởng và điều tiền giữa nhiều địa chỉ.

Phí dịch vụ nền tảng là **0.004 SOL / giao dịch**. Mỗi giao dịch gửi được tối đa **19** địa chỉ với SOL và **8** địa chỉ với token SPL; danh sách dài sẽ bị tách thành nhiều giao dịch nên phải ký nhiều lần.

## Video hướng dẫn

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài ví Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. SOL hoặc token SPL cần gửi, cùng danh sách địa chỉ nhận.
3. Để dư SOL trong ví: ngoài phí dịch vụ còn phải trả phí mạng; nếu địa chỉ nhận là địa chỉ mới, khi gửi SOL sẽ tốn thêm khoảng **0.001 SOL** rent mở tài khoản.
4. Chọn mạng **Mainnet (Main)**. Ảnh demo có thể vẫn hiện 「Connect」dù chưa kết nối thật — khi thao tác thật, hãy kết nối ví và chọn mainnet.

## Các bước thao tác

### 1. Mở gửi hàng loạt và kết nối ví

Mở trang: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer)

Chọn **Solana Mainnet** ở góc phải trên, bấm 「Connect」 để kết nối ví. Kết nối xong, khung xác nhận sẽ hiện số dư và các thông tin liên quan.

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-form.png" alt="Biểu mẫu gửi hàng loạt"><figcaption><p>Biểu mẫu gửi hàng loạt (tài sản gửi / địa chỉ nhận / xác nhận)</p></figcaption></figure>

### 2. Chọn tài sản cần gửi

Trong 「Tài sản gửi」, điền địa chỉ Mint của token; **để trống thì gửi SOL hàng loạt**. Điền xong sẽ thấy số dư tương ứng. Hỗ trợ cả token có phí của SPL Token-2022.

Trang cũng nhắc: địa chỉ mới lần đầu nhận SOL cần khoảng **0.001 SOL** rent; khi gửi SOL tới địa chỉ mới nên gửi hơn **0.002 SOL**, tránh để số dư quá thấp khó dùng về sau.

### 3. Điền địa chỉ nhận và số lượng

Trong vùng soạn 「Địa chỉ nhận」, điền mỗi dòng một mục theo định dạng:

```
Địa chỉ,Số lượng
```

Cũng có thể chỉ điền địa chỉ rồi bấm 「Tự điền số lượng」để bổ sung số lượng chung cho tất cả. Hỗ trợ:

* **Tải tệp lên**: nhập danh sách địa chỉ hoặc cặp 「địa chỉ,số lượng」
* **Xóa trắng**: xóa toàn bộ nội dung đang soạn
* **+ Địa chỉ ngẫu nhiên**: tạo địa chỉ ngẫu nhiên để thử (khi gửi thật hãy thay bằng địa chỉ nhận thật)

Hệ thống tự loại địa chỉ trùng và hiển thị số địa chỉ còn lại. Khung 「Xác nhận」bên phải tổng hợp tổng lượng cần gửi, số dư và số địa chỉ.

### 4. Tự điền số lượng (tùy chọn)

Bấm 「Tự điền số lượng」, chọn:

* **Số lượng đồng nhất**: mọi địa chỉ nhận cùng một số lượng
* **Ngẫu nhiên theo khoảng**: mỗi địa chỉ nhận số lượng ngẫu nhiên trong khoảng min / max

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-same.png" alt="Tự điền số lượng đồng nhất"><figcaption><p>Tự điền số lượng: đồng nhất</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-range.png" alt="Tự điền ngẫu nhiên theo khoảng"><figcaption><p>Tự điền số lượng: ngẫu nhiên theo khoảng</p></figcaption></figure>

### 5. Đối chiếu rồi gửi giao dịch

Khi khung tổng hợp bên phải đã đúng, bấm nút gửi cạnh 「Connect」 (khi đã kết nối, nút này là gửi giao dịch). Ví sẽ bật hộp xác nhận; ký theo từng lô là xong.

* SOL: tối đa 19 địa chỉ mỗi giao dịch
* SPL: tối đa 8 địa chỉ mỗi giao dịch

Khi số địa chỉ vượt giới hạn một giao dịch, phải chia ra ký nhiều lần. Xong tất cả, trang sẽ hiển thị kết quả gửi.

{% hint style="info" %}
Khóa riêng và việc ký đều diễn ra trên trình duyệt, nền tảng không lưu khóa riêng của bạn. Nếu vẫn chưa yên tâm, hãy thao tác bằng một ví mới với số tiền nhỏ.
{% endhint %}

## Kết quả và lưu ý

* Trang báo thành công và bạn tra được bằng mã giao dịch hoặc địa chỉ nhận trên [Solscan](https://solscan.io) tức là lô đó đã lên chuỗi.
* Phí và giới hạn lấy theo ghi chú cuối trang (hiện là 0.004 SOL / giao dịch; SOL 19 địa chỉ, SPL 8 địa chỉ).
* Địa chỉ nhận mới khi nhận SOL sẽ tốn rent; số tiền quá nhỏ có thể khiến địa chỉ đó gần như không gửi được giao dịch nữa.

## Câu hỏi thường gặp

### Q: Mỗi địa chỉ có thể nhận số lượng khác nhau không?

**A:** Được. Điền từng dòng theo `Địa chỉ,Số lượng`, hoặc dùng 「Ngẫu nhiên theo khoảng」để tự điền số lượng khác nhau.

### Q: Nhập danh sách địa chỉ nhận bằng cách nào?

**A:** Có thể dán tay hoặc bấm 「Tải tệp lên」. Hỗ trợ danh sách chỉ có địa chỉ, hoặc định dạng 「địa chỉ,số lượng」.

### Q: Địa chỉ và số dư đều đúng, sao vẫn thất bại?

**A:** Phần lớn là do node hoặc mạng chập chờn. Có thể đổi node, tải lại trang rồi thử lại; đồng thời kiểm tra số dư SOL đủ trả phí dịch vụ và phí mạng.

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
