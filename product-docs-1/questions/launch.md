---
description: 로고 등록, 풀 추가, 락업, 시가총액 운영 그리고 출시 후 자주 묻는 질문.
---

# 상장과 유통

로고 등록, 풀 추가, 락업, 시가총액 운영 그리고 출시 후 자주 묻는 질문입니다. 자세한 조작은 각 기능 튜토리얼을 참고하세요.

## 관련 튜토리얼

- [유동성과 풀 생성](../evm/liquidity/README.md)
- [락](../evm/lock/README.md)
- [시가총액 봇](../evm/market/README.md)

토큰은 발행만으로 끝나지 않고 유통되어야 가치가 생깁니다. 이후의 토큰 관리, 거래 지원, 문제 해결이 프로젝트의 원활한 운영을 좌우합니다. 이것이 이 섹션의 핵심입니다.

### 1. 발행한 토큰은 어디에 있나요?

* 모든 토큰은 '토큰 생성 시 연결한 지갑 주소'로 들어갑니다.

### 2. 지갑에 토큰이 보이지 않는 이유는 무엇인가요?

* 일부 지갑은 토큰을 바로 표시하지 않으므로 사용자 정의 토큰 추가로 직접 추가해야 합니다.

<figure><img src="../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. 발행 후 소스를 공개하고 컨트랙트 코드를 검증하려면 어떻게 하나요?

* 블록체인마다 컨트랙트 검증 요구가 다릅니다.
* EVM 계열 체인(BSC, ETH, Base 등)은 기본적으로 소스가 공개되어 별도 작업이 필요 없습니다.
* X Layer는 직접 소스를 공개해야 합니다([공개 튜토리얼](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng)).
* Solana, Sui, TON은 현재 소스 공개가 필요하지 않습니다.
* TRON은 직접 소스를 공개해야 합니다([공개 튜토리얼](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)).

### 4. 발행한 토큰은 어떻게 거래하나요?

* 토큰에 유동성 풀을 만들어야 거래할 수 있습니다. 블록체인과 거래 플랫폼마다 풀 추가 방식이 다르므로 아래 튜토리얼을 참고하세요.
* [Solana Raydium AMM 유동성 생성(풀 추가) 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Solana Raydium CPMM 유동성 생성(풀 추가) 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Solana 스테이블코인(CLMM) 유동성 추가 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana PumpSwap 유동성 생성 및 매수 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Solana Meteora DLMM 유동성 생성 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [BNB Chain(BSC) 유동성 생성 및 100% 사전 매수 튜토리얼](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy)
* [Sui Cetus 스테이블 풀 생성 튜토리얼](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 5. 풀 없이도 전송할 수 있나요?

* 가능합니다. 토큰 간 전송은 유동성 풀과 무관하며 언제든 전송할 수 있습니다.

### 6. 토큰이 고위험으로 감지되는 이유는 무엇인가요?

* 표준 토큰에는 리스크가 없습니다. 많은 리스크 관리·커스터디 플랫폼이 컨트랙트 권한, 풀 규모, 보유 분포 등 여러 규칙으로 리스크를 판단하며 플랫폼마다 로직이 다릅니다. 복잡한 기능(추가 발행, 블랙리스트 등)은 표시되기 쉽습니다. 같은 토큰이라도 OKX에서는 문제가 없고 바이낸스에서는 문제가 있다고 나올 수 있습니다. 리스크가 신경 쓰인다면 **표준 토큰**을 만드는 것을 권장합니다.

### 7. 토큰 프로필 로고가 보이지 않는 이유는 무엇인가요?

* 지갑, 블록체인, 플랫폼마다 표시 규칙이 다릅니다.
* **유료 표시:**&#xC77C;부 플랫폼(Ave, TP 지갑 등)은 유료로 표시합니다.
* **자동 표시:**&#xC77C;부 플랫폼(OKX 지갑 등)은 Solana 체인 이미지를 기본 표시할 수 있습니다.
* **수동 업로드:**&#xC77C;부 블록체인(BSC, ETH 등)은 이미지를 직접 업로드하고 공식 웹사이트·SNS 등 자료를 제출해 심사를 받아야 합니다.
* **데이터 연동:**&#xC77C;부 플랫폼(PancakeSwap, Trust 지갑 등)은 CMC, CG 데이터를 연동합니다.
* 로고 등록은 그룹 관리자 [@xuxugege](https://t.me/xuxugege)에게 문의하세요.

<figure><img src="../.gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. 토큰 가격이 표시되지 않는 이유는 무엇인가요?

* 가격 표시는 플랫폼이 결정합니다.
* 표시 지원: 유동성 풀을 만들고 거래가 이루어지면 Ave, Dextool, GMGN 등에서 가격이 표시되며 OKX 지갑도 표시할 수 있습니다.
* 표시 미지원: TP 지갑 등은 '높은 거래 활발도, 많은 보유자, 큰 풀' 조건을 충족해야 표시될 수 있으며 통일된 기준은 없습니다.

### 9. 토큰용 공식 웹사이트와 백서를 만들어야 하나요?

* 자금과 기술이 허락한다면 만드는 것을 권장합니다. 성숙한 토큰 프로젝트에는 공식 웹사이트, 백서, Telegram 그룹, X 계정, Medium 블로그, Discord가 필요합니다.
* 추가 제안:
* 감사 회사에 의뢰해 토큰 감사 보고서를 받으세요.
* CMC(CoinMarketCap) 등재를 신청하세요.
* CG(CoinGecko) 등재를 신청하세요.

### 10. 발행한 토큰을 오프라인 사업, 회사, 앱과 결합할 수 있나요?

* 결합의 복잡도에 따라 다르지만 일반적으로 쉽지 않습니다. 연동을 전담할 기술 인력이 필요하고 토큰 자체도 규정을 준수해야 합니다.

### 11. 발행한 토큰을 다른 블록체인에서 사용할 수 있나요?

* 기술적으로는 가능하지만 크로스체인 브리지를 구축해야 합니다. 브리지를 통해 토큰을 한 체인에서 여러 블록체인으로 옮길 수 있으며, 브리지가 없으면 불가능합니다.

### 12. 발행 후 풀 추가나 로고 등록에 쓸 자금이 없으면 프리세일을 먼저 할 수 있나요?

* 가능합니다. 프리세일은 본인 토큰으로 미리 자금을 모은 뒤 그 자금으로 토큰을 마케팅하는 방식입니다.
* [룬 프리세일](https://www.gtokentool.com/createInscription), [IDO 프라이빗 프리세일](https://www.gtokentool.com/idov2?chainId=56).

### 13. 누가 유동성 풀을 만들 수 있나요?

* 이론적으로는 토큰을 보유한 어떤 주소든 만들 수 있지만 보통은 프로젝트 측이 만듭니다. '거래 수동 시작' 기능을 켰다면 프로젝트 측 외에는 만들 수 없습니다.

### 14. 풀을 만든 뒤 사용자는 어디서 거래하나요?

* 일반적으로 풀을 만든 곳에서 거래합니다. 예를 들어 BSC는 PancakeSwap, ETH는 Uniswap, Solana는 Raydium 등에서 거래합니다.

### 15. 토큰을 OKX Web3 지갑이나 TP 지갑의 스왑에서 바로 거래할 수 있나요?

* 반드시 그렇지는 않습니다. 지갑은 집계 DEX를 사용하며 자체 요건을 충족하는 토큰만 지원합니다(예: TP 스왑, Phantom 내장 스왑은 토큰 요건이 명확합니다). 특정 지갑에서 거래되지 않는다면 해당 지갑 고객센터에 문의하세요.

### 16. 유동성 풀을 만들려면 얼마가 필요한가요? 최소 기준이 있나요?

* 첫 유동성 풀 생성에는 전 세계 공통의 '최소 기준'이 없으며 이론적으로는 아주 적은 금액도 넣을 수 있습니다. 얼마를 넣을지(USDT, BNB, ETH 등)는 전적으로 예산과 프로젝트 목표에 달려 있으며 강제 기준은 없습니다.

### 17. 투입 자금이 많거나 적으면 어떤 영향이 있나요?

* 일반적으로 투입 자금이 많을수록 거래 가능한 토큰 수량이 많아집니다.
* 100 USDT를 넣으면 사용자가 한 번에 100~200 USDT어치 토큰을 살 수 있습니다.
* 10 USDT를 넣으면 사용자가 한 번에 10 USDT어치만 살 수 있습니다.

### 18. 자금은 적게 넣으면서 사용자는 많이 살 수 있는 방법이 있나요?

* 일반적으로 풀에 같은 금액의 USDT가 있어야 사용자가 매수할 수 있습니다. 하지만 스테이블 풀에서는 다른 방식이 가능합니다.
* Solana에서는 [CLMM 스테이블 풀 생성](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)을 이용할 수 있습니다. '단일 자산으로 풀 추가' 방식으로 발행한 토큰만 넣고 USDT 같은 가치 토큰 없이도 사용자가 매수할 수 있어 '작은 풀, 큰 금액' 거래가 가능합니다.

### 19. 유동성 풀에 토큰을 전부 넣어야 하나요? 남겨 둘 수 있나요?

* 물론입니다. 첫 유동성 생성 시 풀에 임의 수량의 토큰을 넣을 수 있으며(총 공급량 초과 불가) 전부 넣을 필요는 없습니다. 얼마를 남길지는 전적으로 본인이 정합니다.

### 20. 풀의 토큰이 다 팔리면 어떻게 되나요?

* 풀 컨트랙트 로직상 '풀 토큰이 완전히 팔리는' 상황은 발생하지 않습니다. 매수할수록 풀의 토큰은 줄지만 가격이 점차 오릅니다. 따라서 풀의 토큰은 0에 무한히 가까워지고 가격은 무한대에 가까워집니다. 즉 수량이 완전히 0이 되지는 않고 서서히 줄어들며, 가격이 오를수록 살 수 있는 수량도 줄어듭니다. 풀의 토큰을 늘리려면 유동성을 추가하면 됩니다.

* <mark style="color:blue;">중요:</mark> 풀 주소로 토큰을 직접 전송하면 풀의 USDT가 빠져나갈 수 있으므로 절대 직접 전송하지 마세요.

### 21. 풀에 넣은 자금을 다시 찾을 수 있나요?

* 유동성 풀을 만들면 풀 지분을 나타내는 LP(유동성 증서) 토큰을 받습니다. 이 LP 토큰을 소각하지 않았다면 언제든지 풀의 자산을 인출할 수 있습니다. 다만 실제 인출 가능 수량은 현재 풀에 있는 자산에 따라 달라집니다.

### 22. 다른 사람이 내 토큰을 사면 돈은 어디로 가나요? 내 주소로 바로 오나요?

* 아닙니다. 다른 사람이 토큰을 사면 돈은 유동성 풀로 들어가고 풀이 토큰을 지급합니다. 매도할 때는 토큰이 풀로 들어가고 풀이 돈을 지급합니다. 즉 전체 흐름은 유동성 풀을 통해 이루어집니다. 사용자가 토큰을 살 때 낸 돈을 받으려면 풀을 제거해야 합니다.
* 사용자 매수: 돈이 풀로 들어가고 풀이 사용자에게 토큰 지급.
* 사용자 매도: 토큰이 풀로 들어가고 풀이 사용자에게 돈 지급.
* 프로젝트 수금: 풀을 제거해야 사용자 매수 자금을 받을 수 있습니다.

### 23. 다른 사람이 내 토큰을 산 뒤 매도하지 못하도록 동결할 수 있나요?

* 발행한 토큰에 블랙리스트 기능이 있으면 가능합니다. 다만 이 기능은 위험도가 높아 해당 기능이 있는 토큰은 고위험으로 감지될 수 있습니다.

### 24. 토큰 가격은 어떻게 정해지나요?

* 초기 가격은 첫 풀 추가 비율로 정해집니다. 100 U와 토큰 100개를 넣으면 상장 가격은 1 U이고, 100 U와 토큰 10,000개를 넣으면 0.01 U가 됩니다.
* 100 USDT + 토큰 100개 → 초기 가격 1 USDT/개
* 100 USDT + 토큰 10,000개 → 초기 가격 0.01 USDT/개
* 가격 등락은 매수·매도에만 달려 있습니다. 매수세가 매도세보다 크면 오르고 반대면 내립니다. 간단히 말해 많이 살수록 오르고 많이 팔수록 내립니다.

### 25. 토큰 가격을 고정할 수 있나요?

* 스테이블 풀을 만들면 가격이 좁은 범위에서 움직이도록 해 상대적으로 안정적인 가격을 유지할 수 있습니다.
* [Solana CLMM 스테이블 풀 생성 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana Meteora DLMM 유동성 생성 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Sui Cetus 스테이블 풀 생성 튜토리얼](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 26. Solana에서 풀을 만들려면 마켓 ID가 필요하다고 들었는데 사실인가요?

* 꼭 그렇지는 않습니다. Solana에서 플랫폼이 제공하는 풀 유형은 AMM, AMM V4, CPMM, CLMM, PumpSwap, DLMM 스테이블 풀 여섯 가지입니다. 이 중 AMM만 마켓 ID가 필요하며(AMM 생성 전 마켓 ID를 만들고 비용을 지불해야 함) 이 비용을 내고 싶지 않다면 다른 유형으로 만들 수 있습니다. 아래 튜토리얼을 참고하세요.
* [Solana Raydium AMM 유동성 생성(풀 추가) 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Solana Raydium CPMM 유동성 생성(풀 추가) 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Solana 스테이블코인(CLMM) 유동성 추가 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana PumpSwap 유동성 생성 및 매수 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Solana Meteora DLMM 유동성 생성 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. 마켓 ID란 무엇인가요?

* OpenBook Market ID는 토큰이 DeFi 플랫폼에서 거래되도록 하는 고유 ID입니다. 이 ID를 통해 각 거래 플랫폼이 유동성을 인식하며, 하나의 ID는 하나의 거래 쌍(예: USDT/SOL)에만 대응합니다. 과거에 쓰이던 방식으로 필수는 아닙니다.
* [마켓 ID 생성 도구](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket), [마켓 ID 생성 튜토리얼](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation).

### 28. 풀을 만들었는데도 거래 시 유동성 부족이 뜨는 이유는 무엇인가요?

* 보통 두 가지 원인이 있습니다.
* DEX가 해당 유동성을 지원하지 않음(예: OKX 지갑의 집계 DEX가 일부 풀을 지원하지 않음).
* 거래 수량이 풀의 토큰 수량보다 큼 → 유동성을 늘리거나 거래 금액을 낮춰야 합니다.

### 29. BNB 거래 쌍으로 유동성을 만들었는데 USDT로 구매할 수 있나요?

* 가능합니다. 유동성 풀이 USDT를 자동으로 BNB로 바꿔 풀에 보관하므로 걱정 없이 스왑할 수 있습니다.
