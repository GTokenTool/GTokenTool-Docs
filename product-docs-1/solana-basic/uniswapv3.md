---
description: 'Uniswap V3 집중 유동성에서 포지션을 추가·제거. 수수료 등급과 가격 구간 설정.'
---

# Uniswap V3 유동성 추가 / 제거 튜토리얼

Uniswap V3는 '집중 유동성'을 사용합니다. 특정 가격 구간에서만 유동성을 제공할 수 있어 자금 효율이 V2보다 높지만 가격이 구간을 벗어나면 수수료 수익이 멈춥니다. 배당, 이체세 등 메커니즘이 있는 토큰은 V2에만 넣고 V3에는 넣지 마세요.

## 준비 사항

1. EVM 지갑([MetaMask 설치 튜토리얼](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation))과 해당 네트워크 전환.
2. 지갑에 Gas용 네이티브 코인과 풀에 넣을 두 토큰.
3. 거래 쌍, 수수료 등급, 가격 구간 확인.
4. 메커니즘(배당, 이체세 등)이 있는 토큰은 V3에 풀을 추가하지 마세요.

## 진행 단계

### 1. 풀 페이지에서 새 포지션 생성

'Pools' → '+ New Position'을 누르고 두 토큰을 선택합니다.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-position.png" alt=""><figcaption><p>V3 포지션 생성</p></figcaption></figure>

### 2. 수수료 등급 선택

0.05%는 스테이블코인 쌍, 0.3%는 일반 자산, 1%는 마이너 자산에 적합합니다. 수수료가 높을수록 건당 수수료 수입은 크지만 체결은 적을 수 있습니다.

### 3. 가격 구간 설정

Min Price는 최저가, Max Price는 최고가, Current Price는 현재 체결가입니다. 구간이 좁을수록 자금 효율이 높지만 가격이 쉽게 구간을 벗어나 수수료 수익이 멈춥니다.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-price-range.png" alt=""><figcaption><p>가격 구간 설정</p></figcaption></figure>

### 4. 수량 입력 및 승인

어떤 코인에 처음 유동성을 제공할 때는 먼저 승인이 필요합니다. USDT를 예로 들면 'Approve USDT'를 누르고 승인 후 'Add'를 누릅니다.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-deposit-amounts.png" alt=""><figcaption><p>승인 및 수량 입력</p></figcaption></figure>

### 5. 추가 확인

다시 'Add'를 눌러 확인하고 온체인 반영을 기다립니다. 성공하면 풀 페이지에서 포지션을 볼 수 있습니다.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-review.png" alt=""><figcaption><p>유동성 추가 확인</p></figcaption></figure>

### 6. 포지션 증서 확인

'In range'를 누르면 이 포지션을 나타내는 NFT를 볼 수 있습니다. 거래 쌍, 수수료, ID, 가격 구간이 표시됩니다.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-position-nft.png" alt=""><figcaption><p>V3 포지션 NFT</p></figcaption></figure>

### 7. 유동성 제거

풀 페이지에서 'Remove Liquidity'를 누르고 제거할 수량을 입력합니다. 전량 제거는 `Max`를 누른 뒤 'Remove'를 누릅니다.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-modal.png" alt=""><figcaption><p>유동성 제거</p></figcaption></figure>

다시 확인하고 온체인 반영을 기다립니다. 제거 후에도 포지션 NFT는 남을 수 있지만 Uniswap에서는 Inactive(비활성)로 표시됩니다.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-review.png" alt=""><figcaption><p>제거 확인</p></figcaption></figure>

## 결과와 주의사항

* V3 포지션은 특정 가격 구간의 유동성을 나타내는 NFT입니다. 제거 후에도 NFT가 남을 수 있지만 상태가 비활성으로 바뀝니다.
* V3는 LP 배당, 보유자 배당 같은 복잡한 컨트랙트를 지원하지 않고 표준 코인만 지원합니다. 메커니즘이 있는 토큰은 반드시 V2에 넣으세요.
* 가격이 구간을 벗어나면 포지션이 수수료를 벌지 못하고 한쪽 자산만 남을 수 있어 직접 구간을 조정해야 합니다.
* V3 풀은 V2처럼 제3자 락업 플랫폼에서 잠그기 어려우므로 장기 유동성 약속 전에 확인하세요.
* Arbitrum의 Uniswap은 V3만 있으며 V2 메커니즘이 필요하면 SushiSwap V2를 사용합니다.

## 자주 묻는 질문

### Q: V3와 V2 중 어떻게 선택하나요?

**A:** 표준 코인으로 자금 효율을 높이려면 V3, 배당·이체세 등 메커니즘이 있는 토큰은 V2를 사용하세요.

### Q: 가격 구간을 좁게 설정하는 것이 더 좋나요?

**A:** 구간이 좁을수록 자금 효율이 높지만 가격이 쉽게 구간을 벗어나 수수료 수익이 멈춥니다. 최고 수익만 보지 말고 본인의 가격 판단에 맞춰 설정하세요.

### Q: 제거 후에도 포지션 NFT가 보이는 이유는 무엇인가요?

**A:** V3 포지션은 NFT입니다. 유동성을 제거해도 NFT가 남을 수 있지만 Uniswap에서 비활성으로 표시되고 수수료를 더 만들지 않습니다.

### Q: V3 풀도 잠글 수 있나요?

**A:** 제3자 락업 플랫폼의 V3 지원은 제한적입니다. 장기 잠금 약속이 필요하면 먼저 V2로 풀을 만들고 락업 도구를 사용하세요.

### Q: 배당 토큰을 V3에 넣으면 왜 안 되나요?

**A:** V3는 표준 ERC-20만 지원하며 배당, 이체세 같은 메커니즘이 V3 풀에서 정상 작동하지 않거나 거래가 실패할 수 있습니다.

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
