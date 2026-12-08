---
description: 'Gửi hàng loạt Solana: ký một lần để gửi SOL hoặc token SPL tới nhiều địa chỉ.'
icon: list
---

# Hướng dẫn gửi hàng loạt Solana

Công cụ gửi hàng loạt của GTokenTool dùng để gửi SOL hoặc token SPL từ **một ví** tới nhiều địa chỉ: nhập token, dán/tải lên địa chỉ nhận và số lượng, xác nhận rồi ký theo lô. Phù hợp airdrop, thưởng và phân bổ đa ví.

Phí nền tảng **0.004 SOL / giao dịch**. SOL tối đa **19** địa chỉ/tx; SPL tối đa **8**. Danh sách dài sẽ tách nhiều giao dịch và cần ký nhiều lần.

## Video hướng dẫn

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Chuẩn bị

1. Ví Solana ([Hướng dẫn cài Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. SOL hoặc token SPL cần gửi và danh sách địa chỉ nhận.
3. Để đủ SOL: ngoài phí dịch vụ còn phí mạng; địa chỉ mới nhận SOL cần khoảng **0.001 SOL** rent.
4. Chọn mạng **Mainnet (Main)**. Ảnh demo có thể hiện 「Connect」 khi chưa kết nối — hãy kết nối ví và dùng mainnet.

## Các bước

### 1. Mở gửi hàng loạt và kết nối ví

Mở: [https://sol.gtokentool.com/vi/batchTool/batchTransfer](https://sol.gtokentool.com/vi/batchTool/batchTransfer)

Góc phải chọn **Solana Mainnet**, bấm 「Connect」. Sau khi kết nối, khung xác nhận hiện số dư.

<figure><img src="../../.gitbook/assets/01-batch-transfer-form.png" alt="Form gửi hàng loạt (asset / người nhận / xác nhận)"><figcaption><p>Form gửi hàng loạt (asset / người nhận / xác nhận)</p></figcaption></figure>

### 2. Chọn asset cần gửi

Trong 「Chuyển asset」, dán Mint token; **Để trống để gửi SOL**. Sau khi nhập sẽ thấy số dư. Hỗ trợ token phí SPL Token-2022.

Địa chỉ mới lần đầu nhận SOL cần \~**0.001 SOL** rent; nên gửi > **0.002 SOL** tới địa chỉ mới.

### 3. Nhập địa chỉ nhận và số lượng

Trong ô 「Người nhận」, mỗi dòng một người nhận:

```
địa_chỉ,số_lượng
```

Có thể chỉ dán địa chỉ rồi bấm 「Tự điền số tiền」.

* **Tải tệp lên**: nhập địa chỉ hoặc danh sách `địa_chỉ,số_lượng`
* **Xóa hết**: xóa ô soạn
* **+ Địa chỉ ngẫu nhiên**: tạo địa chỉ ngẫu nhiên mẫu (đổi sang địa chỉ thật trước khi gửi)

Hệ thống gộp trùng và hiện 「Tổng số ví」. Cột 「Xác nhận」 tóm tắt tổng cần, số dư và số địa chỉ.

### 4. Tự điền số lượng (tuỳ chọn)

Bấm 「Tự điền số tiền」 rồi chọn:

* **Cùng số tiền cho tất cả**: cùng một số lượng cho mọi địa chỉ
* **Ngẫu nhiên trong khoảng**: ngẫu nhiên trong min/max cho từng địa chỉ

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-modal.png" alt="Tự điền: cùng số tiền"><figcaption><p>Tự điền: cùng số tiền</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-random-range.png" alt="Tự điền: ngẫu nhiên theo khoảng"><figcaption><p>Tự điền: ngẫu nhiên theo khoảng</p></figcaption></figure>

### 5. Kiểm tra và gửi

Xem tóm tắt bên phải, bấm nút gửi cạnh 「Connect」. Duyệt từng lô trong ví.

* SOL: tối đa 19 địa chỉ / giao dịch
* SPL: tối đa 8 địa chỉ / giao dịch

Vượt hạn mức thì ký nhiều lần. Xong sẽ thấy kết quả.

{% hint style="info" %}
Khóa riêng và chữ ký xử lý trên trình duyệt; nền tảng không lưu private key. Nếu chưa yên tâm, dùng ví mới số dư nhỏ.
{% endhint %}

## Kết quả & lưu ý

* Trang báo thành công và tra được trên [Solscan](https://solscan.io) (hash hoặc địa chỉ nhận) nghĩa là lô đã on-chain.
* Phí & hạn mức theo chân trang (hiện 0.004 SOL/tx; SOL 19, SPL 8).
* Địa chỉ mới nhận SOL mất rent; số quá nhỏ có thể khiến địa chỉ khó gửi tiếp.

## Câu hỏi thường gặp

### Q: Mỗi địa chỉ nhận số lượng khác nhau được không?

**A:** Được. Điền `địa_chỉ,số_lượng` hoặc dùng 「Ngẫu nhiên trong khoảng」.

### Q: Import địa chỉ nhận thế nào?

**A:** Dán tay hoặc tải tệp. Hỗ trợ chỉ địa chỉ hoặc `địa_chỉ,số_lượng`.

### Q: Địa chỉ và số dư đúng sao vẫn lỗi?

**A:** Thường do node/mạng. Đổi RPC, tải lại và thử lại; kiểm tra SOL đủ phí dịch vụ + mạng.

## Kết nối GTokenTool

* **Telegram**: [Tham gia nhóm Telegram](https://t.me/gtokentool)
* **Twitter (X)**: [Theo dõi cập nhật](https://x.com/gtokentool)
* **Docs**: [Xem tài liệu GitBook](https://docs.gtokentool.com/)
* **GitHub**: [Kho GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [Đăng ký YouTube](https://www.youtube.com/@GTokenTool)

> **Cảnh báo rủi ro & miễn trừ**
>
> GTokenTool có thể sửa, đổi hoặc hủy thông báo này bất cứ lúc nào mà không cần báo trước.
>
> Thông tin chỉ để tham khảo. GTokenTool không khuyến nghị hay bảo đảm bất kỳ tài sản ảo, sản phẩm hay khuyến mãi nào. Giá biến động mạnh, rủi ro cao. **Đầu tư thận trọng.**
