---
description: 'SushiSwap에서 유동성 추가·제거. 거래 쌍 선택, 수수료, 승인, 풀 제거 포함.'
---

# SushiSwap 유동성 추가 / 제거 튜토리얼

SushiSwap은 자동 시장 조성(AMM) 기반 탈중앙화 거래소로, 유동성 추가와 제거를 같은 풀 입구에 모아 두었습니다. 이 글은 V2 스타일 포지션으로 전 과정을 진행합니다.

## 준비 사항

1. EVM 지갑([MetaMask 설치 튜토리얼](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)).
2. 지갑에 Gas용 네이티브 코인과 풀에 넣을 두 토큰.
3. 네트워크와 거래 쌍 확인. SushiSwap은 여러 체인에 배포되어 있어 네트워크를 잘못 고르면 풀을 찾지 못합니다.
4. 토큰 컨트랙트 주소와 기본 풀 코인. 이름이 같은 가짜 토큰을 고르지 마세요.

## 진행 단계

### 1. 풀 페이지를 열고 지갑 연결

[https://www.sushi.com/pools](https://www.sushi.com/pools)에 접속해 `Create Position`을 누르고 지갑을 연결합니다.

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>SushiSwap 풀 열기</p></figcaption></figure>

### 2. 네트워크와 거래 쌍 선택

오른쪽 위 네트워크가 맞는지 확인한 뒤 유동성을 추가할 두 토큰을 선택합니다.

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>네트워크와 거래 쌍 선택</p></figcaption></figure>

### 3. 수수료와 가격 구간 선택

자산 유형에 따라 수수료를 선택하고 가격 구간을 설정합니다.

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>수수료와 구간 선택</p></figcaption></figure>

### 4. 유동성 수량 입력 및 승인

양쪽 수량을 입력하고 페이지 안내에 따라 승인을 완료합니다.

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>수량 입력 및 승인</p></figcaption></figure>

### 5. 미리보기 및 확인

`Preview`를 눌러 상세를 확인합니다.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>미리보기</p></figcaption></figure>

확인 후 `Add Liquidity`를 누르고 지갑에서 거래를 승인합니다. 완료하면 LP 토큰이 지갑으로 들어옵니다.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>유동성 추가</p></figcaption></figure>

### 6. 유동성 제거

`Pools` → `My Positions`를 누르고 포지션을 찾아 엽니다.

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>내 포지션</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>포지션 상세</p></figcaption></figure>

`Decrease Liquidity`를 누릅니다.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>유동성 감소</p></figcaption></figure>

제거 수량을 입력하고 `Remove`를 누른 뒤 지갑에서 확인합니다.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>제거 확인</p></figcaption></figure>

## 결과와 주의사항

* 풀 추가에 성공하면 LP 토큰을 받고 지분에 따라 거래 쌍의 수수료를 받습니다.
* 풀 제거는 본인 지분만 가능하며 다른 사람의 유동성은 인출할 수 없습니다.
* 처음 풀 추가나 제거에는 보통 승인이 필요하며 이후에는 보통 재승인이 필요 없습니다.
* 이체세, 배당, 콜백이 있는 토큰은 V2 방식으로 풀을 추가하고 V3 구간 포지션을 선택하지 마세요.
* 각 단계마다 Gas가 필요하며 제출 전에 네트워크와 컨트랙트 주소를 확인하세요.

## 자주 묻는 질문

### Q: SushiSwap은 어떤 체인을 지원하나요?

**A:** 여러 EVM 체인에 배포되어 있습니다. 유동성을 추가하기 전에 오른쪽 위 네트워크와 토큰이 있는 체인이 일치하는지 확인하세요.

### Q: 풀 제거로 돌려받는 수량이 예치할 때와 같은가요?

**A:** 다릅니다. 현재 비율로 두 토큰을 돌려받으며 수량은 가격과 수수료 수익에 따라 달라지고 비영구적 손실이 발생할 수 있습니다.

### Q: 풀 추가 후 언제든 제거할 수 있나요?

**A:** 가능합니다. 풀 제거에는 플랫폼 요금이 없고 Gas만 지불합니다.

### Q: 내 포지션이 보이지 않는 이유는 무엇인가요?

**A:** 지갑 주소, 네트워크, 풀 페이지가 올바른지 먼저 확인하세요. 네트워크나 지갑을 바꾸면 포지션이 보이지 않습니다.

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
