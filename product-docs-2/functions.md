---
description: "GTokenTool biến chuỗi vận hành on-chain “phát hành token → thêm pool → khóa → phân phối hàng loạt → vận hành vốn hóa” thành công cụ có sẵn: chuyển theo chuỗi, dùng ngay."
---

# Tổng quan tính năng

### BNB Chain (www.gtokentool.com)

| Phân loại | Tính năng | Mô tả ngắn | Lối vào |
| ------- | -------------- | ------------------------------------------------------- | ------------------------------------------------------------------------- |
| Phát hành | Phát hành token một cú nhấp | Chuẩn / chia thưởng lỗ đen / hoàn lưu marketing / chia thưởng người giữ / thêm pool LP / lãi theo số dư / chia thưởng NFT, 7 loại | [tokenfactory](https://www.gtokentool.com/tokenfactory)                   |
| Pre-sale | Tạo pre-sale (rune / inscription) | Giá cố định, đốt-airdrop và giới hạn mua | [createInscription](https://www.gtokentool.com/createInscription)         |
| Pre-sale | Pre-sale | Mua token mới giá cố định on-chain, xem giá, tiến độ và số lượng mỗi suất theo thời gian thực | [fwlist](https://www.gtokentool.com/fwlist)                               |
| Thanh khoản | Thêm / rút thanh khoản V2 | Thêm pool, rút pool thông thường | [addliquidity](https://www.gtokentool.com/addliquidity)                   |
| Thanh khoản | Tạo pool ổn định V3 | Tạo pool PancakeSwap V3 dải hẹp bằng một token | [stableSwap](https://www.gtokentool.com/stableSwap)                       |
| Thanh khoản | Tạo pool và mua tranh cùng lúc | Tạo pool và mua đợt đầu trong cùng khối | [createLiquidityAndBuy](https://www.gtokentool.com/createLiquidityAndBuy) |
| Sàn nội bộ / giao dịch | Sàn nội bộ Flap | Tạo sàn nội bộ và mua hàng loạt | [flap](https://www.gtokentool.com/flap)                                   |
| Sàn nội bộ / giao dịch | Khu vực Four | Tạo trên Four.meme và mua theo bó lệnh | [bundle](https://www.gtokentool.com/bundle)                               |
| Sàn nội bộ / giao dịch | Bán một cú nhấp | Bán theo bó nhiều địa chỉ cùng khối, hỗ trợ FOUR / V2 / V3 | [FourSell](https://www.gtokentool.com/FourSell)                           |
| Hàng loạt | Chuyển khoản / airdrop hàng loạt | Gửi token tối đa 200 địa chỉ một lần | [sendertoken](https://www.gtokentool.com/sendertoken)                     |
| Hàng loạt | Thu gom hàng loạt | Gom tài sản từ nhiều ví về một địa chỉ | [collection](https://www.gtokentool.com/collection)                       |
| Hàng loạt | Gửi NFT hàng loạt | Chuyển nhiều NFT một lần | [sendernft](https://www.gtokentool.com/sendernft)                         |
| Khóa | Khóa token | Khóa token của bạn theo kỳ hạn / tuyến tính | [tokenlock](https://www.gtokentool.com/tokenlock)                         |
| Khóa | Khóa thanh khoản LP | Khóa pool, chứng minh không rug | [lplock](https://www.gtokentool.com/lplock)                               |
| Khóa | Lịch sử khóa của tôi | Xem lịch sử khóa của chính bạn | [lockrecords](https://www.gtokentool.com/lockrecords)                     |
| Staking | Tạo staking đào coin | Phần thưởng hằng ngày, thời gian khóa và hoa hồng giới thiệu | [mining](https://www.gtokentool.com/mining)                               |
| Staking | Danh sách staking đào coin | Xem token staking, phần thưởng và số người tham gia | [miningList](https://www.gtokentool.com/miningList)                       |
| Staking | Tạo NFT staking | Kết hợp đào NFT với token thưởng | [pledgeNFT](https://www.gtokentool.com/pledgeNFT)                         |
| Staking | Danh sách NFT staking | Phần thưởng và số người tham gia của bể NFT | [miningListnft](https://www.gtokentool.com/miningListnft)                 |
| Vận hành | Quản lý vốn hóa (bot vốn hóa) | Tự động tạo giao dịch / vốn hóa, tra được hội viên và thưởng giới thiệu | [bot](https://www.gtokentool.com/bot)                                     |
| Vận hành | IDO pre-sale | Thiết lập thời gian, hạn mức, tỷ giá và thưởng giới thiệu | [idov2](https://www.gtokentool.com/idov2)                                 |
| Vận hành | Tăng địa chỉ nắm giữ | Tăng số địa chỉ nắm giữ bằng cơ chế | [increaseAddr](https://www.gtokentool.com/increaseAddr)                   |
| Ví | Công cụ ví | Tạo hàng loạt, ví vanity, tra số dư hàng loạt, chuyển ẩn danh | [wallet](https://www.gtokentool.com/wallet)                               |
| Tài sản | Quản lý token | Quản lý token đã phát hành | [managetokens](https://www.gtokentool.com/managetokens)                   |
| Công cụ | Tạo NFT | Phát hành NFT một cú nhấp | [nft](https://www.gtokentool.com/nft)                                     |
| Công cụ | Địa chỉ vanity hợp đồng | Tạo địa chỉ hợp đồng dễ nhớ | [tool/vanity](https://www.gtokentool.com/tool/vanity)                     |

### Solana (sol.gtokentool.com)

| Phân loại | Tính năng | Mô tả ngắn | Lối vào |
| --- | ------------------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Phát hành | Phát hành token một cú nhấp | Chuẩn / token thuế Token-2022 / chia thưởng người giữ | [Token/createToken](https://sol.gtokentool.com/Token/createToken)                                                           |
| Phát hành | Nhân bản token | Sao chép một token đã có | [Token/cloneToken](https://sol.gtokentool.com/Token/cloneToken)                                                             |
| Phát hành | Quản lý quyền | Mint thêm, cập nhật metadata, đổi quyền, đóng băng, đốt, rút phí | [Token/management](https://sol.gtokentool.com/Token/management)                                                             |
| Phát hành | Snapshot / audit token | Snapshot người giữ, audit hợp đồng | [Token/Snapshot](https://sol.gtokentool.com/Token/Snapshot) · [Token/audit](https://sol.gtokentool.com/Token/audit)         |
| NFT | Mint NFT | Mint NFT một cú nhấp | [nft-mint](https://sol.gtokentool.com/nft-mint)                                                                             |
| Thanh khoản | Tạo / rút pool | Tạo pool, rút pool lẻ hoặc hàng loạt | [liquidityManagement](https://sol.gtokentool.com/liquidityManagement/CreatePool)                                            |
| Khóa | Tạo khóa | Khóa token | [locks/createLock](https://sol.gtokentool.com/locks/createLock)                                                             |
| Hàng loạt | Chuyển khoản / thu gom hàng loạt | Gửi hàng loạt, thu gom hàng loạt | [batchTransfer](https://sol.gtokentool.com/batchTool/batchTransfer) · [gather](https://sol.gtokentool.com/batchTool/gather) |
| Ví | Tạo ví hàng loạt / vanity / di chuyển tài sản / chuyển tiếp / WSOL | Quản lý nhiều ví và di chuyển tài sản | [walletManagement](https://sol.gtokentool.com/walletManagement)                                                             |
| IDO | Pre-sale | Phát hành và mua trước | [ido](https://sol.gtokentool.com/ido)                                                                                       |
| Vận hành | Vốn hóa / mua chỉ định / bán theo dõi / đóng băng tự động | Công cụ làm giá và giao dịch trên Raydium / Pump / Jup | [market](https://sol.gtokentool.com/market)                                                                                 |
| Vận hành | Bộ công cụ Pump | Mua theo bó / bán / mua khi di chuyển / giao dịch nhỏ / mua làm giá | [pump](https://sol.gtokentool.com/pump)                                                                                     |

### Các chuỗi khác (tóm tắt)

* **Ethereum / Arbitrum / Base / Core / OKB (X Layer) / Polygon / CFX**: dùng chung bộ công cụ phát hành và hàng loạt của trang chính, chỉ cần chuyển mạng ở đầu trang. Vào thẳng phát hành: [Ethereum](https://www.gtokentool.com/tokenfactory?chainId=1) · [Arbitrum](https://www.gtokentool.com/tokenfactory?chainId=42161) · [Base](https://www.gtokentool.com/tokenfactory?chainId=8453) · [Core](https://www.gtokentool.com/tokenfactory?chainId=1116) · [OKB (X Layer)](https://www.gtokentool.com/tokenfactory?chainId=196) · [Polygon](https://www.gtokentool.com/tokenfactory?chainId=137) · [CFX](https://www.gtokentool.com/tokenfactory?chainId=1030)&#x20;
* **TRON** ([tron.gtokentool.com](https://tron.gtokentool.com)): [Phát hành (kèm công khai source)](https://tron.gtokentool.com/createToken) · [Gửi hàng loạt](https://tron.gtokentool.com/batchSender) · [Thu gom hàng loạt](https://tron.gtokentool.com/collect) · [Thuê năng lượng](https://tron.gtokentool.com/energy)
* **TON** ([ton.gtokentool.com](https://ton.gtokentool.com)): [Phát hành](https://ton.gtokentool.com/create) · [Gửi đa chữ ký](https://ton.gtokentool.com/send?tab=0) · [Tạo ví hàng loạt](https://ton.gtokentool.com/send?tab=2) · [Thu gom hàng loạt](https://ton.gtokentool.com/collection) · [Thanh khoản](https://ton.gtokentool.com/fluidity/create)
* **SUI** ([sui.gtokentool.com](https://sui.gtokentool.com)): [Phát hành](https://sui.gtokentool.com/Token/createToken) · [Mint thêm](https://sui.gtokentool.com/Token/mint) · [Quản lý quyền / từ bỏ](https://sui.gtokentool.com/Token/management) · [Đốt](https://sui.gtokentool.com/Token/burn) · [Chặn / đóng băng](https://sui.gtokentool.com/Token/block) · [Chuyển hàng loạt](https://sui.gtokentool.com/batchTool/batchTransfer) · [Tạo pool và LP](https://sui.gtokentool.com/LiquidityManagement/createPool) · [Bot vốn hóa](https://sui.gtokentool.com/market)

### Giới hạn hỗ trợ chuỗi

* Các **công cụ "chơi"** của trang chính (sàn nội bộ Flap, khu vực Four, mua/bán cùng khối, quản lý vốn hóa, IDO, pre-sale, đào coin…) **chỉ có trên mạng chính BNB Chain**; chuỗi không hỗ trợ vẫn xem được nhưng nút thao tác bị vô hiệu và nhắc chuyển mạng.
* Solana có bộ công cụ vốn hóa / Pump **riêng**, độc lập với bộ của BNB.
* Mọi công cụ có thể vào thẳng chuỗi EVM chỉ định bằng `?chainId=`, ví dụ `?chainId=56` (BNB), `?chainId=8453` (Base).

### Phí

Xem trang [Phí dịch vụ](https://docs.gtokentool.com/fu-wu-fei-yong), thực tế lấy theo hiển thị thời gian thực của nền tảng.

### Bắt đầu từ đâu

* Phát hành trên BNB → [tokenfactory](https://www.gtokentool.com/tokenfactory)
* Phát hành trên Solana → [Token/createToken](https://sol.gtokentool.com/Token/createToken)
* Đã phát hành, cần mở bán → [Thêm thanh khoản](https://www.gtokentool.com/addliquidity) (BNB) · [Tạo pool](https://sol.gtokentool.com/liquidityManagement/CreatePool) (Solana)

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
