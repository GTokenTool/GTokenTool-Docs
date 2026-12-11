---
description: 'Uniswap V2에서 유동성을 생성·추가. 양쪽 수량 설정, 승인, 확인.'
---

# Uniswap V2 유동성 추가 / 제거 튜토리얼

Uniswap V2는 자동 시장 조성(AMM) 방식입니다. 두 토큰을 비율에 맞춰 풀에 예치하고 LP 토큰을 받아 거래 수수료를 벌어들입니다. 배당, 이체세 등 메커니즘이 있는 토큰은 보통 V2 풀에 넣어야 합니다.

## 준비 사항

1. EVM 지갑([MetaMask 설치 튜토리얼](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation))과 Ethereum 전환.
2. 지갑에 Gas용 ETH와 풀에 넣을 두 토큰.
3. 토큰 컨트랙트 주소와 기본 풀 코인(ETH 또는 USDT 등 표준 코인).
4. 양쪽 수량과 초기 가격 계획.

## 진행 단계

### 1. Uniswap 풀 페이지를 열고 지갑 연결

[https://app.uniswap.org/pool](https://app.uniswap.org/pool)을 엽니다.

'Pools'를 누르고 지갑을 연결합니다.

<figure><img src="../.gitbook/assets/en-solb-uniswap-pools-page.png" alt=""><figcaption><p>풀 페이지 열기</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-uniswap-choose-wallet.png" alt=""><figcaption><p>지갑 연결</p></figcaption></figure>

### 2. V2 풀 선택

<figure><img src="../.gitbook/assets/en-solb-uniswap-select-v2.png" alt=""><figcaption><p>V2 선택</p></figcaption></figure>

### 3. 풀 생성 또는 V2 유동성 추가

V2 페이지를 열면 추가한 유동성이 보이고 없으면 '유동성을 찾을 수 없음'이 표시됩니다.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-add.png" alt=""><figcaption><p>쌍 생성 또는 V2 유동성 추가</p></figcaption></figure>

* **쌍 생성**: 새 거래 쌍을 만들며 처음 풀을 추가할 때 선택합니다.
* **풀 가져오기**: 이미 있는 풀을 가져옵니다.
* **V2 유동성 추가**: 기존 풀에 유동성을 더합니다.

### 4. 토큰 선택 및 가격 비율 설정

컨트랙트 주소로 토큰을 찾고 ETH(또는 다른 기본 풀 코인)와 짝을 짓습니다.

<figure><img src="../.gitbook/assets/en-solb-uniswap-token-address.png" alt=""><figcaption><p>컨트랙트 주소로 토큰 선택</p></figcaption></figure>

양쪽 수량을 입력합니다. 비율이 초기 가격을 결정합니다.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-amounts.png" alt=""><figcaption><p>양쪽 수량 입력</p></figcaption></figure>

### 5. 승인 및 확인

'승인'을 누르고 지갑에서 승인한 뒤 '공급'을 누르고 지갑에서 풀 추가를 확인합니다. 두 단계가 끝나면 LP 토큰이 지갑으로 들어옵니다.

## 결과와 주의사항

* 풀 추가에 성공하면 LP 토큰을 받고 지분에 따라 거래 쌍의 수수료를 받습니다.
* 어떤 토큰에 처음 풀을 추가할 때는 승인이 필요하며 같은 토큰의 이후 추가에는 보통 재승인이 필요 없습니다.
* 풀 제거 시 현재 비율로 두 토큰을 돌려받으며 수량은 예치할 때와 다를 수 있고 비영구적 손실이 발생할 수 있습니다.
* 풀이 없으면 첫 추가가 거래 쌍을 생성하므로 제출 전에 비율과 초기 가격을 확인하세요.
* 각 단계마다 Gas가 필요하며 제출 전에 지갑에서 금액과 컨트랙트 주소를 확인하세요.

## 자주 묻는 질문

### Q: 유동성 풀이란 무엇인가요?

**A:** 스마트 컨트랙트에 잠긴 두 토큰으로 거래자가 매매하고 유동성 제공자가 지분에 따라 수수료를 받습니다.

### Q: Uniswap V2와 V3의 차이는 무엇인가요?

**A:** V2는 전 가격 구간을 사용해 모든 표준 코인을 넣을 수 있고, V3는 집중 유동성으로 표준 코인에만 적합하므로 메커니즘이 있는 토큰은 V2에 넣어야 합니다.

### Q: 풀 추가 후 자산은 어떻게 변하나요?

**A:** 두 토큰이 풀에 들어가고 LP 토큰을 받습니다. 가치는 가격에 따라 변하며 상환 시 비율대로 양쪽 자산을 돌려받고 비영구적 손실이 발생할 수 있습니다.

### Q: 풀 유동성은 어떻게 계산되나요?

**A:** V2는 `x × y = k`를 사용합니다. 양쪽 준비금의 곱이 상수로 유지되며 거래가 비율과 가격을 바꿉니다.

### Q: 풀 추가 후 언제든 나갈 수 있나요?

**A:** 가능합니다. 풀 제거에는 플랫폼 요금이 없고 Gas만 지불하며 현재 비율로 두 토큰을 상환받습니다.

## GTokenTool 연결

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/GTokenTool/GTokenTool-Docs)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> **리스크 안내 및 면책 조항**
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**
