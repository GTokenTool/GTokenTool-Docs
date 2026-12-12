---
description: "Gắn logo, thêm pool, khóa, vận hành vốn hóa và các câu hỏi thường gặp sau khi lên sàn"
---

# Lên sàn và lưu thông

Gắn logo, thêm pool, khóa, vận hành vốn hóa và các câu hỏi thường gặp sau khi lên sàn. Thao tác chi tiết xem hướng dẫn từng tính năng.

## Hướng dẫn liên quan

- [Thanh khoản và tạo pool](../evm/liquidity/README.md)
- [Khóa](../evm/lock/README.md)
- [Bot vốn hóa](../evm/market/README.md)

Token sau khi phát hành cần lưu thông mới tạo ra giá trị, không phải “tạo xong là hết”; việc quản lý token, hỗ trợ giao dịch và xử lý sự cố sau đó quyết định dự án có vận hành trơn tru hay không — đây chính là giá trị cốt lõi của phần này.

### 1. Sau khi phát hành, token nằm ở đâu?

* Toàn bộ token vào “địa chỉ ví đã kết nối khi tạo token”.

### 2. Vì sao trong ví không thấy token?

* Một số ví không hiển thị token trực tiếp, cần tự thêm token thủ công.

<figure><img src="../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. Sau khi phát hành, làm sao công khai source? Xác minh mã hợp đồng?

* Yêu cầu xác minh hợp đồng khác nhau theo blockchain:
* Chuỗi EVM (BSC, ETH, Base…), mặc định công khai, không cần thao tác;
* X Layer cần bạn công khai thủ công ([hướng dẫn công khai](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng));
* Solana, Sui, Ton tạm thời không cần công khai;
* TRON cần công khai thủ công ([hướng dẫn công khai](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)).

### 4. Sau khi phát hành, làm sao giao dịch được?

* Cần tạo bể thanh khoản cho token thì mới giao dịch được. Cách thêm pool khác nhau theo blockchain và sàn giao dịch; đọc chi tiết các hướng dẫn sau:
* [Hướng dẫn tạo thanh khoản Raydium AMM (thêm pool) trên Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Hướng dẫn tạo thanh khoản Raydium CPMM (thêm pool) trên Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Hướng dẫn thêm thanh khoản stablecoin (CLMM) trên Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Hướng dẫn tạo thanh khoản và mua trên PumpSwap (Solana)](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Hướng dẫn tạo thanh khoản Meteora DLMM trên Solana](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Hướng dẫn tạo thanh khoản và mua trước 100% trên BSC](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy)
* [Hướng dẫn tạo pool ổn định Cetus trên Sui](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 5. Không thêm pool có chuyển khoản được không?

* Được; chức năng chuyển token không phụ thuộc vào việc có bể thanh khoản hay không, lúc nào cũng chuyển được.

### 6. Vì sao token bị phát hiện rủi ro cao?

* Token chuẩn không có rủi ro nào. Nhiều nền tảng kiểm soát rủi ro hoặc lưu ký đánh giá dựa trên quyền hợp đồng, quy mô bể thanh khoản, phân bố người giữ…; logic của mỗi nền tảng khác nhau, tính năng phức tạp (như mint thêm, danh sách đen) dễ bị gắn cờ hơn. Ví dụ cùng một token, OKX kiểm tra không sao nhưng Binance lại báo có vấn đề. Vì vậy nếu bạn quan tâm rủi ro, hãy tạo thẳng **token chuẩn**.

### 7. Vì sao token không hiện ảnh logo?

* Quy tắc hiển thị khác nhau theo ví, blockchain, nền tảng:
* **Hiển thị trả phí:** một số nền tảng (như Ave, ví TP) phải trả phí mới hiển thị;
* **Tự động hiển thị:** một số nền tảng (như ví OKX) có thể mặc định hiển thị ảnh trên Solana;
* **Tự upload:** một số blockchain (như BSC, ETH) cần tự upload ảnh và cung cấp website, mạng xã hội để duyệt;
* **Kết nối dữ liệu:** một số nền tảng (như PancakeSwap, ví Trust) lấy dữ liệu từ CMC, CG.
* Cần gắn ảnh thì liên hệ quản trị viên nhóm [@xuxugege](https://t.me/xuxugege)

<figure><img src="../.gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. Vì sao token không có giá?

* Việc hiển thị giá do nền tảng quyết định:
* Hỗ trợ hiển thị: sau khi tạo bể thanh khoản và giao dịch, Ave, Dextool, GMGN… có thể hiển thị giá; ví OKX có thể hiển thị;
* Không hỗ trợ: ví TP… cần đạt “độ hot giao dịch cao, nhiều người giữ, bể thanh khoản lớn”mới có thể hiển thị, không có tiêu chuẩn chung.

### 9. Có cần làm website, whitepaper cho token không?

* Nên làm (nếu tài chính, kỹ thuật cho phép). Dự án token trưởng thành thường gồm: website, whitepaper, nhóm Telegram, tài khoản Twitter, blog Medium, Discord.
* Gợi ý nâng cao:
* Liên hệ công ty audit để lấy báo cáo audit token;
* Xin CMC (CoinMarketCap) niêm yết;
* Xin CG (CoinGecko) niêm yết.

### 10. Token tôi phát hành có thể gắn với ngành nghề, công ty hoặc APP ngoài đời không?

* Tùy độ phức tạp của việc tích hợp, nhìn chung không dễ. Cần có người kỹ thuật chuyên trách kết nối, đồng thời bản thân token phải tuân thủ quy định.

### 11. Token tôi phát hành dùng được trên blockchain khác không?

* Về kỹ thuật là làm được, nhưng phải xây cầu liên chuỗi. Qua cầu liên chuỗi, token được chuyển từ một chuỗi sang nhiều blockchain. Không có cầu liên chuỗi hỗ trợ thì không được.

### 12. Phát hành xong không có tiền thêm pool, gắn logo thì có thể pre-sale trước không?

* Được; pre-sale bản chất là dùng token của bạn huy động trước một phần vốn, rồi dùng vốn đó để marketing token.
* [Pre-sale rune](https://www.gtokentool.com/createInscription), [IDO private pre-sale](https://www.gtokentool.com/idov2?chainId=56).

### 13. Ai được tạo bể thanh khoản?

* Về lý thuyết, bất kỳ địa chỉ nào có token đều tạo được, nhưng thường là dự án tự tạo. Nếu bạn bật tính năng “bật giao dịch thủ công”thì ngoài dự án, người khác không tạo được.

### 14. Sau khi tôi tạo bể thanh khoản, người dùng giao dịch ở đâu?

* Thường tạo ở đâu thì người dùng giao dịch ở đó. Ví dụ BSC giao dịch trên PancakeSwap, ETH trên Uniswap, Solana trên Raydium…

### 15. Token có giao dịch trực tiếp bằng hoán đổi nhanh trong ví OKX Web3 hoặc ví TP không?

* Không chắc; ví dùng DEX tổng hợp, chỉ hỗ trợ token đáp ứng yêu cầu của họ (ví dụ hoán đổi nhanh TP, Swap tích hợp Phantom đều có yêu cầu rõ với token). Nếu token của bạn không giao dịch được trên một số ví, hãy hỏi bộ phận hỗ trợ của ví.

### 16. Tạo bể thanh khoản cần bỏ bao nhiêu vốn? Có mức tối thiểu không?

* Khi tạo bể thanh khoản lần đầu, không có “ngưỡng tối thiểu”thống nhất toàn mạng — về lý thuyết bạn có thể bỏ rất ít. Số vốn cụ thể (USDT, BNB, ETH…) hoàn toàn tùy ngân sách và mục tiêu dự án, không có tiêu chuẩn bắt buộc.

### 17. Bỏ vốn nhiều hay ít có ảnh hưởng, khác biệt gì?

* Nhìn chung, bỏ càng nhiều vốn thì lượng token có thể giao dịch càng lớn.
* Bỏ 100 USDT, người dùng mỗi lần mua được 100–200 USDT token;
* Bỏ 10 USDT, người dùng mỗi lần chỉ mua được 10 USDT token.

### 18. Có cách nào bỏ ít vốn mà người dùng vẫn mua được nhiều không?

* Bình thường, bể cần có lượng USDT tương đương thì người dùng mới mua được. Nhưng chế độ pool ổn định làm được điều này.
* Với Solana, có thể [tạo pool ổn định CLMM](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity). Chỉ cần “thêm pool bằng một token”, thêm token của bạn, không cần USDT — vẫn cho người dùng mua, tức là đạt được kiểu giao dịch “pool nhỏ, giá trị lớn”.

### 19. Tạo bể thanh khoản có phải đưa hết token vào không? Có thể giữ lại không?

* Tất nhiên được; lần đầu tạo thanh khoản, bạn có thể thêm bất kỳ lượng token nào vào bể (không vượt tổng cung), không cần đưa toàn bộ vào. Giữ lại bao nhiêu hoàn toàn tùy bạn.

### 20. Token trong pool có bị mua hết không? Mua hết thì sao?

* Theo logic hợp đồng của bể, “token trong pool bị mua hết”không xảy ra. Token trong pool giảm dần khi có người mua nhưng giá sẽ tăng dần. Do đó lượng token trong pool tiến dần về 0, giá token tiến dần đến vô cùng. Vậy nên số token trong pool không hoàn toàn về 0 mà giảm dần, và giá càng cao thì mua được càng ít. Muốn tăng lượng token trong pool, thêm thanh khoản là được.

* <mark style="color:blue;">Lưu ý quan trọng:</mark> không chuyển token trực tiếp đến địa chỉ pool, nếu không USDT trong bể sẽ bị rút sạch.

### 21. Tiền bỏ vào bể có lấy lại được không?

* Khi tạo bể thanh khoản, bạn nhận được token LP (chứng chỉ thanh khoản) đại diện phần của bạn trong bể. Chỉ cần chưa đốt token LP này, bạn có thể rút token trong bể bất cứ lúc nào. Số rút được tùy lượng token hiện có trong bể.

### 22. Người khác mua token của tôi, tiền đi đâu? Có vào thẳng địa chỉ của tôi không?

* Không. Người khác mua token của bạn là đưa tiền vào bể thanh khoản, bể đưa token cho họ. Nếu bán token thì đưa token vào bể, bể đưa tiền cho họ. Toàn bộ quy trình dựa trên bể thanh khoản. Muốn nhận tiền người dùng mua token thì phải rút bể thanh khoản.

* Người dùng mua: chuyển tiền vào bể, bể phát token cho người dùng;
* Người dùng bán: chuyển token vào bể, bể phát tiền cho người dùng;
* Dự án thu tiền: phải rút bể thanh khoản mới nhận được tiền người dùng mua.

### 23. Người khác mua token của tôi, tôi có thể đóng băng để họ không bán được không?

* Nếu token bạn phát hành có tính năng danh sách đen thì làm được. Nhưng tính năng này rủi ro cao; token có nó có thể bị đánh giá là rủi ro cao.

### 24. Giá token được quyết định thế nào?

* Giá khởi điểm của token do tỷ lệ lần thêm pool đầu tiên quyết định. Nếu bạn thêm 100 U và 100 token thì giá lên sàn là 1 U. Nếu thêm 100 U và 10,000 token thì giá lên sàn là 0.01 U, tương tự.

* Thêm 100 USDT + 100 token, giá khởi điểm = 1 USDT/token;
* Thêm 100 USDT + 10,000 token, giá khởi điểm = 0.01 USDT/token.
* Giá tăng giảm chỉ liên quan đến mua bán. Khi lực mua lớn hơn lực bán, giá tăng; ngược lại giảm. Nói đơn giản, mua càng nhiều giá càng tăng, bán càng nhiều giá càng giảm.

### 25. Vậy giá token có thể cố định không?

* Tạo pool ổn định giúp giá token biến động trong biên hẹp, đạt được tương đối ổn định.

* [Hướng dẫn tạo pool ổn định CLMM trên Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Hướng dẫn tạo thanh khoản Meteora DLMM trên Solana](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Hướng dẫn tạo pool ổn định Cetus trên Sui](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 26. Nghe nói tạo bể thanh khoản trên Solana cần market ID?

* Không hoàn toàn. Trên Solana nền tảng cung cấp sáu loại bể: AMM, AMM V4, CPMM, CLMM, PumpSwap và DLMM pool ổn định. Trong sáu loại, chỉ AMM cần market ID (trước khi tạo AMM phải tạo market ID và trả chi phí). Nếu không muốn trả khoản này, chọn loại khác:

* [Hướng dẫn tạo thanh khoản Raydium AMM (thêm pool) trên Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Hướng dẫn tạo thanh khoản Raydium CPMM (thêm pool) trên Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Hướng dẫn thêm thanh khoản stablecoin (CLMM) trên Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Hướng dẫn tạo thanh khoản và mua trên PumpSwap (Solana)](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Hướng dẫn tạo thanh khoản Meteora DLMM trên Solana](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. Vậy market ID là gì?

* Openbook Market ID là một ID duy nhất cho phép token của bạn giao dịch trên nền tảng DeFi. Qua ID này, các sàn nhận diện thanh khoản của bạn; một ID chỉ tương ứng một cặp giao dịch (như USDT/SOL). Đây là sản phẩm lịch sử, không bắt buộc.

* [Công cụ tạo market ID](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket), [hướng dẫn tạo market ID](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation).

### 28. Vì sao đã tạo bể thanh khoản mà giao dịch token vẫn báo thiếu thanh khoản?

* Thường có hai nguyên nhân:
* DEX không hỗ trợ thanh khoản đó (ví dụ DEX tổng hợp của ví OKX không hỗ trợ một số pool);
* Số lượng giao dịch lớn hơn lượng token trong bể, cần thêm thanh khoản hoặc giảm số tiền giao dịch.

### 29. Thanh khoản tôi tạo là cặp BNB, có thể dùng USDT để mua không?

* Được; bể thanh khoản tự động đổi USDT thành BNB trong bể, nên cứ yên tâm hoán đổi.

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
