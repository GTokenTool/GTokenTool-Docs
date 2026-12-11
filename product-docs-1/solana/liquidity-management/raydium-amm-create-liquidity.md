---
description: '통합 유동성 생성 페이지에서 Raydium AMM V4를 선택해 OpenBook 마켓을 자동 생성하고 유동성 공급. 플랫폼 서비스 요금 0.08 SOL/풀.'
---

# Raydium AMM 유동성 생성(풀 추가) 튜토리얼

GTokenTool의 **유동성 풀 생성** 도구는 여러 플랫폼 풀 생성을 한 페이지에 모았습니다. 지갑을 연결하고 풀 유형 '**AMM V4**'를 선택해 토큰 쌍과 수량(또는 가격)을 입력하고 서명하면 온체인에 올라갑니다. 현재 입구는 통합 [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)이며 이 글은 **AMM V4** 절차만 설명합니다. 플랫폼 서비스 요금은 **0.08 SOL/풀**(풀 생성 시 1회)입니다. 온체인 거래 플랫폼 풀 생성비/계정 렌트는 별도로, 메인넷은 견적 유동성 외에 보통 합계 약 **0.80 SOL** 규모(자동 마켓 생성 포함)를 예약하고 테스트넷은 Raydium 풀 생성비가 높아 약 **1.65 SOL**일 수 있습니다. Raydium **AMM V4**(문서에서 AMM V2/V4/표준 풀로도 부르며 본질적으로 같은 표준 AMM).

## 영상 튜토리얼

{% embed url="https://youtu.be/N6rQNz1uoxw" %}

{% embed url="https://youtu.be/pGsl0PbSzCY" %}

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation))과 **Solana Mainnet** 연결.
2. 지갑에 플랫폼 서비스 요금 **0.08 SOL/풀**과 아래 온체인 풀 생성 비용, 네트워크 수수료용 소량 SOL.
3. 풀에 넣을 **대상 토큰**(대체 가능 SPL 또는 Token-2022, NFT는 풀 생성 불가)과 기준 코인 잔액.
4. AMM V4는 견적 유동성 외에 약 **0.65 SOL**(OpenBook/풀 계정 렌트, 플랫폼 요금, Gas 포함)을 예약해야 하며 메인넷 합계는 보통 약 **0.80 SOL** 규모(주입하는 기준 코인 별도)로 페이지 기준입니다.
5. 네트워크 원활(필요 시 VPN/가속기).

## 진행 단계

### 1. 유동성 생성 페이지를 열고 지갑 연결

페이지 [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)을 엽니다.

오른쪽 위 언어가 한국어이고 네트워크가 **Solana Mainnet**인지 확인하고 'Connect'로 토큰을 보유한 지갑을 연결합니다.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-amm-v4.png" alt="CreatePool AMM V4 빈 화면"><figcaption><p>유동성 풀 생성 · Raydium AMM V4(요금: 풀 생성 0.08 SOL)</p></figcaption></figure>

### 2. 풀 유형 'AMM V4' 선택

페이지 상단 풀 유형에서 **AMM V4**를 선택합니다. 항목마다 DEX/풀 컨트랙트가 달라 포지션이 서로 통용되지 않습니다.

AMM V4는 **풀 생성 과정에서 OpenBook 마켓을 자동 생성**하므로 Market ID를 따로 만들거나 입력할 필요가 없습니다.

### 3. 토큰 쌍 선택 및 파라미터 입력

* **기초 토큰 수량**: 대상 토큰 수량, 잔액을 넘지 않게.
* **기준 토큰 수량**: SOL/USDC 등 견적 측 수량, 잔액을 넘지 않게.
* **초기 가격**: 양쪽 수량 비율로 자동 추정, 서명 전 반드시 확인.

### 4. 요금 확인 후 생성 및 서명

페이지 요금 행에 플랫폼 서비스 요금(**0.08 SOL/풀**)이 표시됩니다. 초기 가격과 수량이 맞는지 확인하고 생성/확인 버튼을 눌러 지갑에서 서명합니다.

{% hint style="warning" %}
풀 생성 즉시 거래 가능한 풀이 됩니다. 처음에는 감당 가능한 손실 범위의 자금만 사용하세요. Token-2022에 플랫폼이 지원하지 않는 확장이 있으면 페이지가 서명 전에 차단합니다.
{% endhint %}

\### 5. 풀 정보 저장

생성에 성공하면 **풀 주소**와 거래 서명을 저장하고 지갑에 LP 토큰이나 포지션 NFT가 들어왔는지 확인한 뒤 유동성 추가나 락/소각을 고려하세요.

## 결과와 주의사항

* 플랫폼 서비스 요금 **0.08 SOL/풀**에 온체인 풀 생성비와 네트워크 수수료가 더해집니다.
* 풀 생성은 영구 잠금이 아니며 이후 [유동성 제거](remove-liquidity.md)로 인출할 수 있습니다. '인출 불가'를 증명하려면 [유동성 소각](burn-liquidity.md)이나 [락 생성](../lock/create-lock.md)을 사용하세요.
* A 플랫폼에서 만든 포지션은 B 플랫폼 입구에서 조회되지 않습니다.

## 자주 묻는 질문

### Q: 유동성 풀 생성 비용은 얼마인가요?

**A:** 플랫폼이 **0.08 SOL/풀**로 1회 서비스 요금을 받습니다. 선택한 DEX의 온체인 풀 생성비/렌트와 네트워크 수수료가 추가되며 자세한 내용은 이 페이지 '준비 사항'과 현재 화면 설명을 참고하세요.

### Q: Token-2022를 지원하나요?

**A:** 대체 가능 SPL과 Token-2022를 지원하지만 각 거래 플랫폼은 화이트리스트 확장만 받습니다. 지원하지 않는 확장은 풀 생성 전에 거부됩니다. NFT(소수점 0, 총량 1)는 풀을 만들 수 없습니다.

### Q: OpenBook Market ID를 먼저 만들어야 하나요?

**A:** **AMM V4**를 선택하면 풀 생성 과정이 자동으로 만들며 Market ID를 미리 입력할 필요가 없습니다. CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca는 OpenBook 마켓을 사용하지 않습니다.

### Q: 풀을 만들면 토큰이 영구히 잠기나요?

**A:** 아닙니다. LP나 포지션 NFT를 받고 이후 유동성을 제거할 수 있습니다. LP 소각이나 락 도구를 써야 인출이 제한됩니다.

### Q: Raydium AMM이 Token-2022를 지원하나요?

**A:** 전통적인 AMM V4는 주로 표준 SPL 대상이며 Token-2022는 **CPMM** 등 지원 풀 유형을 우선 선택하세요.

### Q: 초기 유동성이 너무 낮으면 어떻게 되나요?

**A:** 기준 측이 너무 적으면 Raydium이 거부할 수 있습니다(예: 오류 0x39). 양쪽 또는 최소한 기준 측 수량을 늘리세요.

## GTokenTool 연결

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> **리스크 안내 및 면책 조항**
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**
