---
description: '통합 유동성 생성 페이지에서 Raydium CLMM 집중 유동성 선택. 플랫폼 서비스 요금 0.08 SOL/풀.'
---

# Solana 스테이블코인(CLMM) 유동성 추가 튜토리얼

GTokenTool의 **유동성 풀 생성** 도구는 여러 플랫폼 풀 생성을 한 페이지에 모았습니다. 지갑을 연결하고 풀 유형 '**CLMM 스테이블 풀**'을 선택해 토큰 쌍과 수량(또는 가격)을 입력하고 서명하면 온체인에 올라갑니다. 현재 입구는 통합 [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)이며 이 글은 **CLMM 스테이블 풀** 절차만 설명합니다. 플랫폼 서비스 요금은 **0.08 SOL/풀**(풀 생성 시 1회)입니다. 온체인 거래 플랫폼 풀 생성비/계정 렌트는 별도로 공식 약 **0.15 SOL**, 약 **0.25 SOL** 예약을 권장합니다. Raydium **CLMM**(집중 유동성). 설정한 가격 구간 주변에 유동성을 공급하는 데 적합하며 단일 자산 풀(대상 토큰만 예치)을 지원합니다.

## 동영상 튜토리얼

{% embed url="https://youtu.be/cGobK9dgxZ4" %}

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation))과 **Solana Mainnet** 연결.
2. 지갑에 플랫폼 서비스 요금 **0.08 SOL/풀**과 아래 온체인 풀 생성 비용, 네트워크 수수료용 소량 SOL.
3. 풀에 넣을 **대상 토큰**(대체 가능 SPL 또는 Token-2022, NFT는 생성 불가)과 기준 코인 잔액.
4. CLMM 공식 풀 생성비 약 **0.15 SOL**, 합계 약 **0.25 SOL** 규모 + 0.08 플랫폼 요금 예약을 권장하며 페이지 기준.
5. 네트워크 원활(필요 시 VPN/가속기).

## 진행 단계

### 1. 유동성 생성 페이지를 열고 지갑 연결

페이지 [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)을 엽니다.

오른쪽 위 언어가 한국어이고 네트워크가 **Solana Mainnet**인지 확인하고 'Connect'로 토큰을 보유한 지갑을 연결합니다.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-clmm-stable.png" alt="CreatePool CLMM 빈 화면"><figcaption><p>유동성 풀 생성 · Raydium CLMM 스테이블 풀(요금: 풀 생성 0.08 SOL)</p></figcaption></figure>

### 2. 풀 유형 'CLMM 스테이블 풀' 선택

페이지 상단 풀 유형에서 **CLMM 스테이블 풀**을 선택합니다. 항목마다 DEX/풀 컨트랙트가 달라 포지션이 통용되지 않습니다.

CLMM은 **초기 가격**과 예치 수량을 입력해야 하며 가격 구간을 이해해야 합니다. 가격이 본인 구간 안에 있을 때만 수수료를 계속 받습니다.

### 3. 토큰 쌍 선택 및 파라미터 입력

* **초기 가격**: 대상 토큰 1개가 기준 토큰 얼마에 해당하는지.
* **예치 수량**: 페이지 요구에 따라 예치하며 단일 자산 풀을 선택하면 대상 토큰만 예치.
* **수수료 등급**: 페이지가 제공하는 등급에서 선택.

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

### Q: 단일 자산 풀이란 무엇인가요?

**A:** 먼저 대상 토큰만 예치하고 가격 구간을 정하면 반대쪽이 체결 과정에서 형성됩니다. 자금 점유는 적지만 가격이 구간에 머무는 데 의존합니다.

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

