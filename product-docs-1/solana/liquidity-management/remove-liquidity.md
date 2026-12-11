---
description: 'Raydium / PumpSwap / Meteora 등 직접 풀에서 유동성 인출. 서비스 요금 0.005 SOL/회.'
---

# Solana 유동성 제거 튜토리얼

GTokenTool의 **유동성 제거** 도구는 '토큰 컨트랙트 + 기준 코인 + 풀 유형'으로 본인의 직접 포지션을 찾아 서명 후 해당 SOL과 토큰을 지갑으로 인출합니다.

플랫폼 서비스 요금은 **0.005 SOL/회**(페이지: `요금 0.005 SOL`)입니다. 네트워크 수수료는 별도입니다.

지원: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## 준비 사항

1. 해당 포지션을 보유한 Solana 지갑([Phantom 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), 네트워크 **Solana Mainnet**.
2. **0.005 SOL** + 네트워크 수수료 여유.
3. 풀 추가 시 사용한 풀 유형과 기준 코인(SOL / USDT / USDC).

## 진행 단계

### 1. 유동성 제거 페이지를 열고 지갑 연결

페이지 [https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)을 엽니다.

<figure><img src="../../.gitbook/assets/en-solliq-remove-liquidity.png" alt="유동성 제거 빈 양식"><figcaption><p>Solana 유동성 제거(미연결 / 요금 0.005 SOL)</p></figcaption></figure>

### 2. 토큰, 기준 코인, 풀 유형 입력

풀 추가 시와 같은 **V4 / CP / CL / PS / D2**를 선택하고 토큰 컨트랙트와 기준 코인을 입력합니다. 도구는 유형이 일치하는 직접 풀만 인식합니다.

### 3. 포지션 확인 후 제거 수량 설정

풀 ID, LP 총량, 본인 LP 잔액이 표시된 뒤:

* AMM / CPMM / PumpSwap: **LP 수량**으로 인출하며 25/50/75/100% 단축키 사용 가능.
* CLMM / DAMM V2: **0–100%** 비율로 인출하며 100%면 포지션 NFT가 닫힙니다.

### 4. 서명 확인

요금 **0.005 SOL**을 확인하고 서명합니다. 인출 자산은 현재 연결 지갑으로 돌아갑니다. 페이지는 정확한 도착 예상치를 미리 제공하지 않으며 온체인 정산을 기준으로 합니다.

## 결과와 주의사항

* 포지션을 찾지 못하면 기준 코인이나 풀 유형을 잘못 선택했거나 포지션이 다른 DEX에 있을 수 있습니다.
* 풀 제거 권리를 영구 포기하려면 [유동성 소각](burn-liquidity.md)을 사용하세요.
* PumpSwap 다중 포지션은 [일괄 제거](batch-remove-liquidity.md)를 사용할 수 있습니다.

## 자주 묻는 질문

### Q: 제거 전에 얼마를 돌려받는지 볼 수 있나요?

**A:** 페이지에 풀과 LP 정보가 표시되며 실제 수량은 체결 시점 풀 비율로 정산됩니다.

### Q: 0.005 SOL 외에 무엇을 내나요?

**A:** Solana 네트워크 수수료와 우선 수수료를 연결 지갑이 지불합니다.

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
