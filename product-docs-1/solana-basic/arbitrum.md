---
description: 'Arbitrum의 Uniswap V3에서 유동성 추가. 수수료 등급, 가격 구간 설정, 포지션 확인.'
---

# Arbitrum 유동성 추가 튜토리얼

Arbitrum은 Ethereum의 Layer 2로 Gas가 메인넷보다 저렴합니다. Arbitrum에 배포된 Uniswap은 V3이므로 이 글에서는 Uniswap V3로 집중 유동성 포지션을 하나 추가합니다.

## 준비 사항

1. EVM 지갑([MetaMask 설치 튜토리얼](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation))과 Arbitrum One 전환.
2. 지갑에 Arbitrum Gas용 ETH와 풀에 넣을 두 토큰.
3. 거래 쌍, 수수료 등급, 가격 구간 확인.
4. 배당, 이체세 등 메커니즘이 있는 토큰은 Uniswap V3에 넣지 말고 SushiSwap V2를 사용하세요.

## 진행 단계

### 1. 지갑 연결 및 V3 풀 열기

[Uniswap 스왑 페이지](https://app.uniswap.org/swap?chain=arbitrum)를 열고 지갑 네트워크를 Arbitrum으로 전환한 뒤 지갑을 연결하고 V3 풀 페이지를 엽니다.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-swap-page.png" alt=""><figcaption><p>Arbitrum 네트워크 연결</p></figcaption></figure>

### 2. 새 포지션 생성

'New Position'을 누르고 유동성을 제공할 두 토큰을 선택합니다.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-create-pair.png" alt=""><figcaption><p>새 포지션 생성</p></figcaption></figure>

### 3. 가격 구간 입력

Min Price와 Max Price를 설정합니다. 구간이 좁을수록 자금 효율이 높지만 가격이 구간을 벗어나기 쉽습니다.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-price-range.png" alt=""><figcaption><p>가격 구간 설정</p></figcaption></figure>

### 4. 수수료 등급 선택

0.05%는 스테이블코인 쌍, 0.3%는 일반 자산, 1%는 마이너 자산에 적합합니다.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-fee-tier.png" alt=""><figcaption><p>수수료 선택</p></figcaption></figure>

### 5. 양쪽 수량 입력

페이지 안내에 따라 두 토큰 수량을 입력하고 비율과 예상 포지션 정보를 확인합니다.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-deposit-amounts.png" alt=""><figcaption><p>수량 입력</p></figcaption></figure>

### 6. 승인 및 제출

어떤 토큰을 처음 사용할 때는 먼저 승인이 필요하며 이후 지갑에서 추가를 확인합니다. 성공하면 포지션 NFT가 풀 페이지에 표시됩니다.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-review-deposit.png" alt=""><figcaption><p>추가 확인</p></figcaption></figure>

유동성 제거는 같은 풀 페이지의 포지션 관리에서 진행합니다.

## 결과와 주의사항

* Arbitrum의 Uniswap은 V3만 있고 V2가 없습니다. V2 메커니즘이 필요하면 SushiSwap V2를 사용하세요.
* V3 포지션은 NFT이며 가격이 구간을 벗어나면 수수료 수익이 멈추고 한쪽 자산만 남을 수 있습니다.
* 배당, 이체세 등 메커니즘이 있는 토큰은 V3에 넣지 마세요. 정상 작동하지 않을 수 있습니다.
* 풀 추가, 승인, 제거 모두 Arbitrum Gas가 필요하며 제출 전에 네트워크와 컨트랙트 주소를 확인하세요.

## 자주 묻는 질문

### Q: Arbitrum에 Uniswap V2가 없는 이유는 무엇인가요?

**A:** Uniswap은 Arbitrum에 V3만 배포했습니다. V2 방식의 풀 추가가 필요하면 SushiSwap V2 등 V2를 지원하는 DEX를 사용하세요.

### Q: 가격 구간은 어떻게 설정하나요?

**A:** 본인의 가격 판단에 따릅니다. 구간이 좁을수록 자금 효율이 높지만 가격이 벗어나면 수수료 수익이 멈추고, 넓을수록 편하지만 자금 효율이 낮습니다.

### Q: 풀 제거 후 NFT가 남나요?

**A:** V3 포지션 NFT는 남을 수 있지만 비활성으로 표시되고 수수료를 더 만들지 않습니다.

### Q: 배당 토큰도 추가할 수 있나요?

**A:** 권장하지 않습니다. Uniswap V3는 표준 코인에만 적합하며 메커니즘이 있는 토큰은 V2 풀을 사용해야 합니다.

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
