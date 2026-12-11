---
description: Uniswap V2에서 토큰 거래 쌍에 유동성 추가하기.
---

# Uniswap 유동성 추가 튜토리얼

Uniswap은 Ethereum에서 가장 많이 쓰는 탈중앙화 거래소(DEX)입니다. 이 글은 Uniswap V2의 표준 흐름에 따라 토큰과 ETH(또는 다른 토큰)로 거래 쌍을 만들고 유동성을 추가합니다.

## 준비 사항

1. EVM 지갑(예: MetaMask)과 추가할 두 가지 자산.
2. Gas를 지불할 충분한 ETH.
3. 토큰 컨트랙트 주소. 이름이 같은 가짜 토큰을 고르지 않도록 확인하세요.
4. Uniswap V2 유동성 페이지.

## 진행 단계

### 1. Uniswap 유동성 생성 페이지를 열고 지갑 연결

[Uniswap 유동성 추가 페이지 바로가기](https://app.uniswap.org/positions/create/v2)

페이지가 열리면 오른쪽 위의 지갑 연결을 누릅니다.

<figure><img src=".gitbook/assets/en-misc-uniswap-connect-modal.png" alt=""><figcaption><p>Uniswap 열기</p></figcaption></figure>

<figure><img src=".gitbook/assets/en-misc-uniswap-wallet-list.png" alt=""><figcaption><p>지갑 연결</p></figcaption></figure>

### 2. V2 선택

V2는 Uniswap의 이전 버전으로 화면과 조작이 단순해 처음 유동성을 추가할 때 적합합니다.

### 3. 거래 쌍 주소 입력

두 토큰의 컨트랙트 주소를 각각 선택하거나 붙여 넣어 유동성을 제공할 거래 쌍을 만듭니다.

### 4. 추가할 수량 입력

페이지 안내에 따라 두 토큰의 수량을 입력하면 시스템이 현재 풀 비율에 맞춰 반대쪽 수량을 계산합니다.

### 5. 검토 후 생성

'검토'를 누르고 이상이 없으면 '생성'을 누른 뒤 마지막으로 지갑에서 거래를 승인합니다.

<figure><img src=".gitbook/assets/en-misc-uniswap-amounts.png" alt="" width="375"><figcaption><p>수량 입력</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>지갑 확인</p></figcaption></figure>

## 결과와 주의사항

* 추가에 성공하면 LP Token을 받고 해당 거래 쌍의 수수료를 지분에 따라 받습니다.
* 어떤 토큰에 처음 유동성을 추가할 때는 보통 먼저 승인(Approve)을 한 번 하고 나서 추가를 확인해야 합니다.
* 인출할 때는 현재 비율에 따라 두 토큰을 돌려받으며 수량은 예치했을 때와 다를 수 있습니다. 이것이 비영구적 손실입니다.
* 각 단계마다 Gas를 지불해야 하며, 제출 전에 지갑에서 금액과 컨트랙트 주소를 확인하세요.

## 자주 묻는 질문

### Q: 유동성을 추가하면 제 자산은 어떻게 되나요?

**A:** LP Token을 받고 해당 거래 쌍의 거래 수수료(보통 0.3%)를 지분에 따라 받습니다. 수익은 유동성 풀에 자동으로 누적되며 인출할 때 함께 받습니다.

### Q: 유동성 추가 버튼이 회색인 이유는 무엇인가요?

**A:** 가능한 원인:

* 지갑(MetaMask 등)이 연결되지 않음.
* 토큰 잔액 부족.
* 컨트랙트가 토큰을 사용하도록 승인되지 않음.
* 입력 수량이 0이거나 유효하지 않음.

### Q: 인출 수량이 예치했을 때보다 적은 이유는 무엇인가요?

**A:** 비영구적 손실이나 토큰 가격 변동 때문일 수 있습니다. 한 토큰의 가격이 크게 오르면 인출 시 가치가 떨어진 토큰은 더 많이, 오른 토큰은 더 적게 받습니다.

### Q: 유동성을 추가한 뒤 언제든 나갈 수 있나요?

**A:** 가능하지만 Gas가 필요합니다. 나갈 때는 현재 비율로 두 토큰을 인출하며 누적된 수수료 수익이 포함될 수 있습니다.

### Q: 거래 쌍에서 한 토큰이 '-'로 표시되는 이유는 무엇인가요?

**A:** 신규 토큰이거나 유동성이 부족한 경우입니다. 이런 풀은 리스크가 매우 높을 수 있으므로 신중하게 참여하세요.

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
